# Local SQLite data-access layer

## Question

What should Tablecraft use to execute queries against SQLite when application
creators can change their data schema at runtime?

## Recommendation

Make a dedicated, Rust-backed SQLite service the canonical data-access layer.
Expose narrow Tauri commands for the form/query engine rather than a general SQL
bridge to the webview. The service should own a metadata catalog, schema
changes, a validated query/DDL compiler, parameter binding, and migration
history. `rusqlite` is a suitable direct driver to evaluate first.

Treat Prisma-like schema control as an inspiration, not a runtime dependency.
Prisma, Drizzle, and Kysely can remain candidates for fixed, developer-owned
metadata or tooling, but should not define user-created tables at runtime.

## Findings

### Generated ORM clients conflict with runtime-defined tables

- Prisma's data model is written in its schema file and Prisma Client is
  generated from that schema. Its documented existing-database workflow is to
  change the database, run `db pull`, then regenerate the client. This makes a
  dynamic end-user schema dependent on regeneration rather than directly
  queryable at runtime. [Prisma data modeling](https://www.prisma.io/docs/orm/core-concepts/data-modeling), [Prisma Client generation](https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/introduction)
- Prisma TypedSQL still requires unsafe raw-query APIs when columns are chosen
  dynamically at runtime. [Prisma TypedSQL dynamic SQL guidance](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/typedsql)
- Drizzle declares the SQL schema in TypeScript, and Drizzle Kit reads those
  files to compare schemas and generate migrations. It therefore shares the
  same static-schema assumption for the end-user data model. [Drizzle schema declaration](https://orm.drizzle.team/docs/sql-schema-declaration)
- Kysely supplies SQLite dialect and migration APIs, but its compile-time type
  value comes from a TypeScript database interface. Dynamic tables would fall
  back to string names and broad types, so it is not the main answer to a
  creator-defined schema. [Kysely Dialect API](https://kysely-org.github.io/kysely-apidoc/interfaces/Dialect.html), [Kysely Migrator API](https://kysely-org.github.io/kysely-apidoc/classes/migration.Migrator.html)

### Keep SQLite authority behind the desktop boundary

- Tauri's official SQL plugin supports SQLite, migrations, and parameterized
  execution. Its permissions include `sql:allow-execute`, however, so a
  generic frontend SQL interface would be too broad for an application that
  must enforce its own query and migration policy. A narrow command interface
  is the safer product boundary. [Tauri SQL plugin](https://v2.tauri.app/plugin/sql/)
- SQLite parameters stand for values (expressions), not table or column
  identifiers. The service must validate and quote identifiers itself, while
  binding all values through prepared statements. [SQLite expression syntax](https://www.sqlite.org/lang_expr.html)
- SQLite documents a generalized procedure for schema changes it cannot express
  directly: create a replacement table, copy data, drop the old table, rename
  the new one, then rebuild indexes/triggers/views. The migration service needs
  transactions, a durable migration record, and a preview before applying this
  sequence. [SQLite ALTER TABLE documentation](https://www.sqlite.org/lang_altertable.html)
- SQLite notes that prepared statements can be invalidated after schema changes;
  the service should reprepare cached statements after DDL. [SQLite PRAGMA schema_version](https://www.sqlite.org/pragma.html#pragma_schema_version)
- `rusqlite` provides prepared statement parameter binding, transactions, and
  savepoints, matching the primitives this service needs. [rusqlite API documentation](https://docs.rs/rusqlite/latest/rusqlite/)

## Proposed boundary

1. Store the logical schema, relationships, saved-query definitions, and
   migration history in internal SQLite tables in the same application file.
2. Compile form and query-builder requests into a restricted internal AST; only
   the Rust service turns it into SQL.
3. Validate logical identifiers against a small grammar and quote them; bind
   record values as SQL parameters.
4. On a schema edit, compute and display the migration plan, then apply it
   transactionally after confirmation and invalidate prepared-statement caches.
5. Offer a deliberately marked advanced SQL mode later, with the same
   transaction, authorization, and backup/snapshot policy.

## Decision impact

The first architecture should prototype the Rust service and its catalog/query
compiler rather than committing the user schema to Prisma models. A later
decision can choose the exact Rust driver and define the SQL escape hatch.
