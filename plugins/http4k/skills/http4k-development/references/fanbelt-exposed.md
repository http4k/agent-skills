---
module: http4k-fanbelt-exposed
license: Apache-2.0
---

# http4k-fanbelt-exposed Reference

SQL-backed `DocumentStorage` (and optionally presence) for Fanbelt, implemented with JetBrains Exposed (`org.jetbrains.exposed.v1`). A satellite of `http4k-fanbelt`: the core concepts (`DocumentStorage`, `Tenants`, `Tables`, `SqlDatabase`, `Feature`, presence) are documented in `fanbelt.md`. You also need a database module: `http4k-fanbelt-postgres` or `http4k-fanbelt-mysql` (`fanbelt-postgres.md`, `fanbelt-mysql.md`) for the `SqlDatabase`, schema DDL and locking.

## Construction

`ExposedBackend` wraps a `DataSource`, a `SqlDatabase` dialect and an `Events` sink:

```kotlin
val backend = ExposedBackend(dataSource, PostgresDatabase(), runtime.events)

val storage: DocumentStorage = backend.storage(Moshi)          // json: AutoMarshallingJson<*>
val presence: PresenceBackend = backend.presence()              // optional; table defaults to PresenceBackend.TABLE
val custom = backend.presence(TableName.of("my_presence"))
```

From tests (`ExposedPostgresStorageTest`, `ExposedPostgresTenancyTest`):

```kotlin
ExposedBackend(PostgresTestDatabase.dataSource(), PostgresTestDatabase.database, runtime.events).storage(json)
// MySQL: swap in MySqlDatabase() / MySqlTestDatabase
```

There is also a function `ExposedDocumentStorage(db: Database, json, database: SqlDatabase, events)` if you already hold an Exposed `Database`. `ExposedBackend` calls `Database.connect(dataSource)` itself.

Pass the same backend's `storage()` and `presence()` to `AppInfra`; presence from the same backend joins a storage read's transaction, so a read uses one connection.

## Tables

Create tables yourself with the database module's schema DDL (`PostgresSchema.tenants()`, `.documents(name)`, `.jobs()`, `.presence()`; or the `MySqlSchema` equivalents, which also need `MySqlSchema.locks()`). Create `tenants()` first: document tables reference it. A document table has `tenant`, `id`, `seq` (auto-increment), `doc` columns. `PostgresSchemaTest` asserts `SchemaUtils.statementsRequiredToActualizeScheme` finds nothing to change, so you can validate your migrations against Exposed's view.

## Your own tables: TenantTable and tables.exposed

Mix your own relational tables into the same transaction as document storage. Declare tables extending `TenantTable` (it adds a `tenant` varchar(100) column), then use `tables.exposed { }` inside a storage block:

```kotlin
object HatchNotes : TenantTable("hatch_notes") {
    val id = varchar("id", 100)
    val text = varchar("text", 255)
}
object HatchTags : TenantTable("hatch_tags") {
    val note = varchar("note", 100)
    val tag = varchar("tag", 100)
}

storage.write { tenants ->
    tenants.tablesFor(acme).exposed { sql ->
        sql.insert(HatchNotes) { it[this.id] = "n1"; it[this.text] = "hello" }       // tenant column stamped for you
        sql.update(HatchNotes, { HatchNotes.id eq "n1" }) { it[this.text] = "bye" }
        sql.delete(HatchNotes) { HatchNotes.id eq "n1" }
    }
}

storage.read { tenants ->
    tenants.tablesFor(acme).exposed { sql ->
        sql.query { HatchNotes.select(HatchNotes.text) }.map { it[HatchNotes.text] }
        sql.query {                                                                    // joins and subqueries are filtered too
            HatchNotes.join(HatchTags, JoinType.INNER, HatchNotes.id, HatchTags.note)
                .select(HatchNotes.text).where { HatchTags.tag eq "x" }
        }
    }
}
```

`TenantTable` overrides `describe` so every reference to it inside `sql.query`/`update`/`delete` is rewritten to a subselect filtered by the current tenant. Reads, joins and `inSubQuery` subqueries are therefore tenant-safe without writing the predicate.

## Transactions and isolation

- `storage.write { }` / `storage.read { }` open a transaction at the database's `writeIsolation` / `readIsolation`; a plain Exposed `transaction(db) { }` called inside the block joins it, opens no extra connection and rolls back with it (`JoinedTransactionTest`).
- An Exposed transaction inside `read { }` is read-only: writes fail with an error mentioning "read-only".
- Serialization failures/deadlocks (`database.retryable(sqlState)`) retry per the database's `retryPolicy`; the whole block is re-run, so keep blocks idempotent (no external side effects).
- Reads run at `RepeatableRead`, not serializable, so a reader does not abort a contended writer (`ReadTransactionTest`).

## Testing

The module's tests run shared contracts from `http4k-fanbelt` test fixtures against real databases via Testcontainers (`postgres:17-alpine`, `mysql:8.4`): `SqlTransactionContract`, `SqlJobsContract`, `SqlTenancyContract`, `SqlPresenceContract`, `TenantSqlContract`, and `PostgresStorageContract`. For a new backend wiring, extend a contract and override `storage(dataSource, database)`:

```kotlin
class ExposedPostgresStorageTest : PostgresStorageContract() {
    override fun storage(dataSource: DataSource, database: SqlDatabase) = ExposedBackend(dataSource, database) {}.storage(Moshi)
}
```

For app tests that do not need a database use `InMemoryDocumentStorage` (see `fanbelt-testing.md`).

## Gotchas

- `TenantSql.query` throws `IllegalArgumentException` for an aliased `TenantTable` (`HatchNotes.alias("n")`): aliases are not filtered. Use `tables.jooq { }` (needs `http4k-fanbelt-jooq`) or rely on Postgres row-level security instead.
- The tenant column is set for you on `sql.insert`; do not set it in the body.
- Always go through `sql.query/update/delete`; plain Exposed statements on a `TenantTable` outside `tables.exposed { }` are not tenant filtered.
- `tables.exposed { }` is only valid inside a storage `read`/`write` block (it needs the tenant-bound transaction).
- Presence defaults to a table named `PresenceBackend.TABLE`; the `PresenceTable` columns are `key`, `connection`, `who`, `expires_at`, `value` and the DDL must match.
- Your own tables should have `tenant` as a foreign key to the tenants table (`ON DELETE CASCADE`) so tenant deletion cleans them up.
