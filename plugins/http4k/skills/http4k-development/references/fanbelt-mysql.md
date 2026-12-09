---
module: http4k-fanbelt-mysql
license: Apache-2.0
---

# http4k-fanbelt-mysql Reference

MySQL support for Fanbelt SQL storage: the `SqlDatabase` implementation, table DDL, JSON document SQL and cross-node named locks. A satellite of `http4k-fanbelt` (core in `fanbelt.md`). It supplies the dialect; the data access comes from `http4k-fanbelt-exposed` or `http4k-fanbelt-jooq` (`fanbelt-exposed.md`, `fanbelt-jooq.md`). Uses MySQL Connector/J.

## Wiring

```kotlin
val database = MySqlDatabase()                              // default retry policy
val database = MySqlDatabase(retryPolicy = myPolicy)        // RetryPolicy = (attempt) -> Duration? ; null stops retrying

val storage = JooqBackend(dataSource, database, events).storage(Moshi)     // or ExposedBackend(...)
val locks: Locks = storage.locks                            // MySqlLocks, from database.locks(connect, events)
```

Behaviour of `MySqlDatabase`:
- writes run at `ReadCommitted`, reads at `RepeatableRead`;
- each tenant's writes are serialized: `lock` does `INSERT INTO fanbelt_locks (tenant) VALUES (?) ON DUPLICATE KEY UPDATE tenant = tenant`, taking the row lock for the tenant;
- `retryable` is SQLSTATE `40001`; `missingTenant` is error code `1452` (foreign key failure);
- `bind` does nothing: MySQL has no row-level security, so tenant isolation relies on Fanbelt's query filtering.

## Schema (MySqlSchema)

Each function returns a `List<String>` of idempotent `CREATE TABLE IF NOT EXISTS` statements for your migrations:

```kotlin
(MySqlSchema.tenants()
    + MySqlSchema.documents(TableName.of("orders"))        // one per TableName
    + MySqlSchema.jobs()                                   // if the app runs jobs
    + MySqlSchema.presence()                               // if presence is kept in MySQL
    + MySqlSchema.locks()                                  // required: queues each tenant's writes
).forEach(statement::execute)
```

Order: `tenants()` first; document tables have a foreign key to it with `ON DELETE CASCADE`. The test fixture provisions exactly this (`mysqlUrl`), plus its own tables with `tenant VARCHAR(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_bin ... FOREIGN KEY (tenant) REFERENCES fanbelt_tenants (tenant) ON DELETE CASCADE`.

Document table shape: `tenant`, `id` (TEXT, `utf8mb4_bin`), `id_hash BINARY(32)` generated stored (`UNHEX(SHA2(id, 256))`), `seq` auto-increment, `doc JSON`; primary key `(tenant, id_hash)` because keys can exceed MySQL's index length; extra indexes on `seq`, `(tenant, seq)`, `(tenant, id(255))`.

## Document SQL

`MySqlDocumentSql` maps queries to `JSON_EXTRACT` / `JSON_UNQUOTE`, `CAST({0} AS JSON)`, `CAST({0} AS DATETIME(6))` and `COLLATE utf8mb4_bin` for code-point ordering.

## Locks

`MySqlLocks(connect, events)` is a `SessionLocks` using `get_lock(sha1(?), 0)` / `release_lock(sha1(?))`: names are hashed because MySQL limits lock names to 64 characters, so long names still work. Locks are tied to the connection's session: if it dies, MySQL releases them.

## Testing

Fixtures (`testFixtures`): `mysqlUrl` starts a `mysql:8.4` Testcontainer (user/password `test`) and provisions the schema once; `MySqlTestDatabase` provides `dataSource()` and `database`.

```kotlin
class MySqlLocksTest : SessionLocksContract() {
    override fun sessionLocks(connect: () -> Connection, events: Events) = MySqlLocks(connect, events)
    override fun connect(): Connection = DriverManager.getConnection(mysqlUrl)
    override fun terminate(connection: Connection) { /* select connection_id(); kill <id> from another connection */ }
}
```

Backends (`fanbelt-exposed`, `fanbelt-jooq`) reuse `MySqlTestDatabase` in their contract tests. Docker is required.

## Gotchas

- Forgetting `MySqlSchema.locks()` breaks every write (the tenant lock insert fails).
- Collation matters: use `utf8mb4_bin` for tenant and key columns so keys compare case-sensitively; the generated DDL does this for you, hand-written tables referencing the tenants table must match the collation or the foreign key will not create.
- No row-level security: unlike Postgres, a raw SQL query that forgets the tenant sees all tenants.
- Writes are per-tenant serialized, not per-key; there is no key-locking variant for MySQL.
