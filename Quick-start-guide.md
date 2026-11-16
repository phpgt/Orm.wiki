In this guide we will create a small SQLite database, define a student entity and save our first record.

## 1. Install the package

```sh
composer require phpgt/orm
```

The implementation uses PHP 8.4 features, including lazy objects, and needs PDO with the driver for our chosen database. This example uses `pdo_sqlite`.

## 2. Define an entity

An entity is a class implementing the marker interface `GT\Orm\Entity`. We can use ordinary classes or readonly classes.

```php
use GT\Orm\Attribute\AutoIncrementPrimaryKey;
use GT\Orm\Entity;

readonly class Student implements Entity {
    #[AutoIncrementPrimaryKey]
    public int $id;

    public function __construct(public string $name) {}
}
```

The generated ID stays uninitialised until insertion. We can still use constructor promotion for the values we supply ourselves.

## 3. Create a connection and migrate

```php
use GT\Database\Connection\Settings;
use GT\Database\Database;
use GT\Orm\Migration\OrmMigrator;

require "vendor/autoload.php";

$database = new Database(new Settings(
    __DIR__ . "/query",
    Settings::DRIVER_SQLITE,
    __DIR__ . "/app.sqlite",
));

$migrator = new OrmMigrator($database);
$migrator->migrate(Student::class);
```

Make sure `Student` is loaded before calling `migrate()`, either through our autoloader or by including its file. The first migration creates the `Student` table and records a schema snapshot in `_orm`. Repeating it with the same definition makes no changes.

## 4. Save and fetch a student

```php
use GT\Orm\Repository;

$repository = new Repository($database);
$student = $repository->insert(new Student("Ada"));

echo $student->id;

$loaded = $repository->fetch(Student::class, $student->id);
echo $loaded?->name;
```

## 5. Update and delete

```php
$student = $repository->update($student, ["name" => "Ada Lovelace"]);
$deleted = $repository->delete(Student::class, $student->id);
```

`update()` returns a replacement object, which also works for readonly entities. We keep that returned value when we want to use the updated entity.

---

Next, [[Defining entities]] explains the supported property types and defaults.
