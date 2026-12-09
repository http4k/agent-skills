---
module: http4k-fanbelt-postgres
license: Apache-2.0
---

# http4k-fanbelt-postgres Reference

Postgres support for Fanbelt: the `SqlDatabase` implementation, table DDL (`jsonb` documents), write-locking strategies, advisory locks shared across nodes, and a LISTEN/NOTIFY backplane `Transport`. A satellite of `http4k-fanbelt` (core in `fanbelt.md`). Data access comes from `http4k-fanbelt-exposed` or `http4k-fanbelt-jooq` (`fanbelt-exposed.md`, `fanbelt-jooq.md`). Uses the `org.postgresql` driver.

## Wiring

```kotlin
val database = PostgresDatabase()                                   // TenantLocking, default retry policy
val database = PostgresDatabase(KeyLocking)                         // per-key write locks
val database = PostgresDatabase(TenantLocking, retryPolicy = myPolicy)

val storage = ExposedBackend(dataSource, database, events).storage(Moshi)   // or JooqBackend(...)
```

`PostgresDatabase`:
- reads run at `RepeatableRead`; write isolation comes from the locking (`TenantLocking` is `ReadCommitted`, `KeyLocking` is `Serializable`);
- `bind` runs `select set_config('fanbelt.tenant', ?, true)` per transaction, which row-level-security policies can read;
- `retryable` is SQLSTATE `40001` (serialization failure) or `40P01` (deadlock); `missingTenant` is `23503` (foreign key);
- `locks(connect, events)` returns `PostgresLocks`.

## Write locking

`WriteLocking` decides how writes lock and at what isolation:

- `TenantLocking` (default): `pg_advisory_xact_lock(hashtext(tenant))`, so a tenant's writes run one at a time. Keys are ignored.
- `KeyLocking`: writes that supply a `LockKey` lock that key, so writes to different keys of one tenant run side by side, while writes to the same key, or a keyless (whole-tenant) write, wait. Runs `Serializable`, so conflicting writes with different keys on the same row retry rather than lose an update.

```kotlin
val random = LockKey.of("random")
keyed.write { it.tablesFor(acme, random)<RowId, Note>(notes).update(RowId.of("counter")) { note -> note.copy(size = note.size + 1) } }
```

Under `KeyLocking`, pass a `LockKey` as the second argument of `tablesFor(tenant, key)`. 50 writers on one key across 16 threads each apply exactly once; writes with no key behave like `TenantLocking`.

## Schema (PostgresSchema)

Each returns `List<String>` of idempotent statements for your migrations:

```kotlin
(PostgresSchema.tenants()                                  // create first
    + PostgresSchema.documents(TableName.of("orders"))     // one per TableName, FK to tenants ON DELETE CASCADE
    + PostgresSchema.jobs()                                // if the app runs jobs
    + PostgresSchema.presence()                            // if presence is kept in Postgres
).forEach(statement::execute)
```

Document tables are `(tenant, id TEXT, seq BIGSERIAL, doc JSONB, PRIMARY KEY (tenant, id))` with an index on `(tenant, seq)`. There is no locks table (advisory locks need none).

## Row-level security

Because `bind` sets `fanbelt.tenant` each transaction, a policy like this makes a raw query that forgets the tenant still safe (tested in `PostgresStorageContract`):

```sql
alter table rls_notes enable row level security;
create policy tenant_rows on rls_notes using (tenant = current_setting('fanbelt.tenant', true));
```

A connection that never set the tenant sees nothing. The app must connect as a non-owner, non-superuser role for policies to apply.

## Locks

`PostgresLocks(connect, events)` is a `SessionLocks`: `pg_try_advisory_lock(hashtextextended(name, 0))` / `pg_advisory_unlock`. Session-scoped, so if the holder's connection dies Postgres releases the lock.

## PostgresTransport (backplane)

`PostgresTransport(dataSource, channel = ChannelName.default)` implements `Transport` over `LISTEN`/`NOTIFY` so nodes tell each other which topics changed (see `fanbelt.md` for AppInfra transport wiring):

```kotlin
AppInfra(runtime, transport = PostgresTransport(dataSource), ...)
```

- Holds two connections from the data source: one listens (polled every second), one publishes. Topics sent together share one `pg_notify` connection.
- Sets `autoCommit = true` on its own connections, so pools whose connections default to manual commit still deliver.
- On connection loss it emits `BackplaneConnectFailed` / `BackplaneDisconnected` events, retries every second and calls `reconnected()`.
- Ignores its own node's notifications.
- Starts via `runtime.scheduler`, so with a `TestScheduler` nothing polls until you run it.

## Testing

Fixtures: `postgresUrl` starts a `postgres:17-alpine` Testcontainer (trust auth, ICU locale) and provisions the schema once; `PostgresTestDatabase` gives `dataSource()` and `database`; `PostgresStorageContract` is an abstract contract the backends extend:

```kotlin
class ExposedPostgresStorageTest : PostgresStorageContract() {
    override fun storage(dataSource: DataSource, database: SqlDatabase) = ExposedBackend(dataSource, database) {}.storage(Moshi)
}
```

`PostgresTransportTest` extends `TransportContract` and drops connections with `pg_terminate_backend`; use `eventually { }` from `fanbelt-testing.md` for asynchronous delivery. Docker is required.

## Gotchas

- Create `tenants()` before any `documents()` table, and make your own tenant-scoped tables FK to it.
- `KeyLocking` uses `Serializable`: expect retries (`40001`), so write blocks must be safe to re-run.
- Advisory-lock keys are hashed with `hashtext` (32-bit), so distinct keys can rarely collide and merely wait for each other.
- A connection that fails to release session locks is `abort`ed so the pool discards it.
- `PostgresTransport` takes two connections permanently while running: size the pool accordingly.
