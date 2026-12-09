---
module: http4k-fanbelt-jooq
license: Apache-2.0
---

# http4k-fanbelt-jooq Reference

SQL-backed `DocumentStorage` (and optionally presence) for Fanbelt, implemented with jOOQ. A satellite of `http4k-fanbelt` (core concepts in `fanbelt.md`). Pair it with a database module: `http4k-fanbelt-postgres` or `http4k-fanbelt-mysql` (`fanbelt-postgres.md`, `fanbelt-mysql.md`) for the `SqlDatabase`, schema DDL and locking. It is the alternative to `http4k-fanbelt-exposed`; both implement the same contracts.

## Construction

```kotlin
val backend = JooqBackend(dataSource, PostgresDatabase(), runtime.events)

val storage: DocumentStorage = backend.storage(Moshi)       // json: AutoMarshallingJson<*>
val presence: PresenceBackend = backend.presence()           // optional, shares the storage data source
val custom = backend.presence(TableName.of("my_presence"))
```

Tests build a backend with a one-liner per database (`postgres.kt`, `mysql.kt`):

```kotlin
fun postgres() = JooqBackend(PostgresTestDatabase.dataSource(), PostgresTestDatabase.database) {}
fun mysql() = JooqBackend(MySqlTestDatabase.dataSource(), MySqlTestDatabase.database) {}
```

`JooqPresenceBackend(dataSource, name)` joins a storage block's transaction on the same `DataSource` (held per thread, keyed by the data source instance), so presence and storage reads share one connection. Create its table with the database schema, e.g. `PostgresSchema.presence()`.

## Your own tables: tables.jooq

Use `Tables.jooq { dsl -> }` inside a storage block to run jOOQ against the same transaction. The `DSLContext` is configured with the transaction's connection, the dialect detected from it, and a `VisitListener` that rewrites queries for the current tenant:

```kotlin
val notes = table(name("hatch_notes"))
val noteText = field(name("hatch_notes", "text"), String::class.java)

storage.write { tenants ->
    tenants.tablesFor(acme).jooq {
        it.insertInto(notes, field(name("id")), field(name("text"))).values("n1", "hello").execute()   // tenant column appended
        it.update(notes).set(field(name("text"), String::class.java), "bye").where(noteId.eq("n1")).execute()
        it.deleteFrom(notes).where(noteId.eq("n1")).execute()
    }
}
storage.read { tenants ->
    tenants.tablesFor(acme).jooq {
        it.select(noteText).from(notes.join(tags).on(tagNote.eq(noteId))).where(tagName.eq("x")).fetch(noteText)
    }
}
```

What the rewriting does (`TenantFilter`):
- `SELECT`/`UPDATE`/`DELETE`: adds `tenant = ? OR tenant IS NULL` for each named table in the FROM, including joined tables and aliased tables; joins also get a `tenant = ?` on the `ON` clause. Subqueries are rewritten too.
- `INSERT ... VALUES`: appends the `tenant` column and value.

## Testing

Shared contracts from `http4k-fanbelt` fixtures run against Testcontainers Postgres/MySQL: `SqlTransactionContract`, `SqlJobsContract`, `SqlTenancyContract`, `SqlPresenceContract`, `TenantSqlContract`, `PostgresStorageContract`:

```kotlin
class JooqPostgresStorageTest : PostgresStorageContract() {
    override fun storage(dataSource: DataSource, database: SqlDatabase) = JooqBackend(dataSource, database) {}.storage(Moshi)
}
```

Use `InMemoryDocumentStorage` for tests that need no database (see `fanbelt-testing.md`).

## Gotchas

- Your tables need a `tenant` column (varchar(100)). Plain tables without it will fail once rewritten.
- The tenant column is set for you: `INSERT` that names `tenant` throws "The tenant is set for you", and `INSERT ... SELECT` throws "Insert from a select can't be stamped with the tenant".
- Rows with `tenant IS NULL` are visible to every tenant on reads and updated/deleted by them (global rows), so do not leave the column nullable by accident.
- Qualify column names with the table (`name("hatch_notes", "text")`) in joins; aliased columns use the alias name (`name("n", "text")`).
- `tables.jooq { }` is only valid inside a storage `read`/`write` block; the connection is the transaction's, so do not close it or commit/rollback yourself.
- Retry: `DataAccessException` and `SQLException` states in `database.retryable()` re-run the whole block under `retryPolicy`; keep blocks free of external side effects.
- Reads use `readIsolation` (RepeatableRead); writes use the database's write locking and isolation.
