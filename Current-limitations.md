These pages describe the current `schema-migrations` branch while Orm is being prepared for a first stable release. We can use this page to distinguish implemented behaviour from the work still ahead.

## Implemented

- Typed public entity properties, readonly entities, scalar conversion, backed enums and UTC date and time conversion.
- One manually supplied or auto-incrementing primary key per entity.
- Repository insert, replacement update, fetch, generator-based fetch-all and delete operations.
- Lazy entity references and lazy collections, with initial junction rows written on owner insertion.
- Schema generation for SQLite and MySQL, stored snapshots, safe change planning, initial baselining and stale-plan checks.
- An ORM migration command for WebEngine integration.

## Schema evolution

Destructive and data-dependent migrations are detected but cannot yet be completed through a supported custom migration API. Renames, backfills, type conversions, manual-change acknowledgement and rollback still need a workflow.

There is no live-schema drift check or replayable set of migration files. Safety classifications are deliberately limited: even making a column nullable is currently blocked. A stored snapshot describes the intended schema, rather than proving that the live database matches it.

SQLite table rebuilds copy modelled columns into a replacement table. They do not preserve unmodelled indexes, triggers or other custom schema objects. MySQL DDL may commit implicitly, so transaction wrapping does not guarantee an all-or-nothing migration.

## Relations and collections

There is no automatic insertion of related entities, persistence of later collection membership edits, inverse-relation synchronisation, cascade deletion or orphan removal. Junction tables allow duplicate pairs.

Foreign-key enforcement needs care: the current MySQL SQL generator emits inline references, and SQLite enforcement depends on connection configuration. Orm does not configure referential actions. Dangling lazy references also need better error handling.

## Mapping and querying

Composite primary keys, configurable table and column names, general union types, PHP arrays and arbitrary value objects are not supported. Index and uniqueness declarations are not exposed as entity attributes.

Repository queries have a small matching API. There is no pagination, eager loading or batch relation loading API. The repository cache does not observe database changes made elsewhere, and there is no automatic unit of work or dirty tracking.

## Further reading

The [[Schema migrations]], [[Relations and collections]] and [[Working with repositories]] pages explain the supported paths and the practical consequences of these limits.
