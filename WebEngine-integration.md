In a WebEngine project with the ORM migration integration available, `gt migrate` can discover our entity classes and run the same planning and application workflow as `OrmMigrator`.

## Configuration

```ini
[orm]
migrate=true
; entity_path=class
```

`orm.migrate` enables or disables ORM migrations and defaults to enabled when unset. Entity discovery uses `orm.entity_path`, then `app.class_dir`, then `class`. Relative paths are resolved from the project directory.

The command discovers classes implementing `GT\Orm\Entity`. Our normal application autoloading and class files should be in place before running it.

Connection settings come from the project's Database configuration: `database.query_path`, `database.driver`, `database.schema`, `database.host`, `database.port`, `database.username` and `database.password`.

## Run or preview

From our project directory:

```sh
gt migrate
gt migrate --orm-plan
```

The ORM preview lists changes and their safety classification; it does not print the SQL. For executable SQL we can inspect `MigrationPlan::getSqlList()` in PHP.

`--orm-plan` prevents application of ORM changes. It is not a dry run for the independent SQL-file migration stage of the combined command.

## Skip ORM migrations

```sh
gt migrate --no-orm
```

This leaves the SQL-file migration workflow available while skipping the ORM stage. Setting `orm.migrate=false` also disables that stage.

## Record an initial baseline

```sh
gt migrate --orm-baseline
```

This records our current entity schema without changing the application tables. It is for adopting existing matching tables before any ORM history exists. It does not verify their structure, and it cannot be combined with `--orm-plan`.

## SQL files and ORM entities

In the combined workflow, SQL migrations in `query/_migration` run first, followed by ORM migrations. Either stage can be absent. Their histories are independent, and manual SQL changes are not automatically reflected in the ORM snapshot.

The ORM stage reports an up-to-date schema when there are no changes, and skips when no entity classes are found. Unsafe plans return status `2`; other migration failures return status `1`. A plan containing both safe and unsafe changes is not partially applied.

> [!NOTE]
> These commands depend on WebEngine's integration with this branch. Orm itself provides the `MigrateCommand` class; installing the library alone does not install a standalone `gt` executable. We can always use the PHP API described in [[Schema migrations]].

---

See [[Current limitations]] when assessing what is ready for our application.
