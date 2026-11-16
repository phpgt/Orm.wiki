Orm stores a description of the schema it has applied, then compares it with our current entity classes whenever we run migrations. We do not need to create a migration file for each safe addition.

## First migration

```php
use GT\Orm\Migration\OrmMigrator;

$migrator = new OrmMigrator($database);
$count = $migrator->migrate(Student::class, Lesson::class);
```

Without history, the starting schema is empty. Orm generates the tables and records the resulting schema in `_orm`. The return value is the number of executed schema SQL statements, not the number of tables or history records.

The entity list is authoritative. It must include every entity we want Orm to manage, including relation targets and collection item classes. Removing one describes a table removal; passing only the entity we have just edited is not an incremental migration request.

## How changes are detected

Each call builds a logical schema from the loaded entity definitions, including column names, storage types, nullability, explicit defaults, primary keys, auto-increment and relation references. It compares that schema with the latest stored snapshot.

This happens when we run migrations, rather than when we edit a file or fetch a record. Unchanged definitions produce an empty plan and no new history row. PHP-only changes, such as methods or constructor defaults, do not change the SQL schema.

## Preview a change

```php
$plan = $migrator->plan(Student::class, Lesson::class);

foreach($plan->diff->getChangeList() as $change) {
    echo $change->type->name . " " . $change->tableName . PHP_EOL;
}

if($plan->isExecutable()) {
    foreach($plan->getSqlList() as $sql) {
        echo $sql . PHP_EOL;
    }
}
```

Planning does not apply the SQL or create the history table. Unsafe plans contain the descriptions of changes but no executable SQL list.

We can apply a reviewed plan with `$migrator->apply($plan)`. If history has changed since planning, application raises `StaleMigrationPlanException` for a non-empty executable plan. We should create a fresh plan before continuing.

## Which changes are automatic?

| Change | Current handling |
| --- | --- |
| Create a table | Safe; applied automatically |
| Add a nullable column | Safe; applied automatically |
| Add a column with an explicit SQL default | Safe; applied automatically |
| Add a non-nullable column without a SQL default | Requires data handling; blocked |
| Add or remove only auto-increment on an existing key | Safe; applied automatically |
| Make a nullable column non-nullable | Requires data handling; blocked |
| Other column alterations, including making a column nullable | Classified as destructive; blocked |
| Remove a column or table | Destructive; blocked |
| Change the primary key | Destructive; blocked |
| Rename a property or entity table | Seen as removal and addition; blocked |

The safety check uses schema definitions, not row contents. A required new column without a default is blocked even if the table happens to be empty. A PHP default does not count as a SQL default; see [[Defining entities]].

If any change is unsafe, the whole ORM plan is blocked. Calling `apply()` raises `UnsafeMigrationException`; safe changes are not applied separately.

## Applying subsequent migrations

After a safe change, running `migrate()` again generates the transition from the latest snapshot to our current classes. SQLite uses column additions where possible and rebuilds tables for executable alterations. MySQL uses the corresponding create or alter statements.

Orm runs the SQL and appends a snapshot through its transaction helper. SQLite rollback behaviour is covered by integration tests. We should not assume transactional rollback of MySQL schema changes: DDL can commit implicitly, so a failure may leave partially applied changes.

## What is stored in history?

The `_orm` table contains a migration identifier, UTC timestamp, schema hash, previous hash and the complete serialised schema. It records successive applied schemas, rather than PHP migration classes or SQL scripts.

There is no exported, replayable migration sequence or rollback API. A database that skips intermediate application versions receives a direct comparison with the current classes; intermediate data transformations are not replayed.

## Adopting existing tables

If our database already matches the entities, we can record a baseline once:

```php
$migrator->baseline(Student::class, Lesson::class);
```

Baselining records the supplied schema without inspecting or changing the existing application tables. We need to verify the match ourselves, before editing the entity definitions. It refuses when history already exists.

## Changes that need our data decisions

Renaming a populated column, backfilling values and converting existing data need an explicit migration workflow. This branch detects and blocks such changes, but does not yet provide that workflow or a supported way to record a manually completed later change in ORM history.

Running manual SQL alone does not resolve the blocked plan: comparison still uses the old `_orm` snapshot. Re-running `baseline()` is not a solution either, because existing history is rejected. We should treat this as a current feature gap when planning a project that needs those changes.

## Actual tables and stored snapshots

Orm compares entity definitions with history, not live table definitions. It does not detect manual database drift. If tables already exist without history, a normal first migration attempts to create them; use baselining only after checking that they already match.

ORM history in `_orm` is separate from Database's `_migration` table and its numbered SQL files. There is no automatic reconciliation between the two histories.

---

For the command-line workflow, continue with [[WebEngine integration]].
