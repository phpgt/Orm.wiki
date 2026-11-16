`phpgt/orm` lets us work with database records as typed PHP objects. We describe our data with entity classes, use a repository to read and write it, and generate schema changes from those same classes.

Relations use PHP's lazy objects, so we can follow an entity's properties without loading the whole object graph at once.

> [!NOTE]
> Orm is still being prepared for its first stable release. These pages describe the implementation on the `schema-migrations` branch. The [[Current limitations]] page explains which parts still need work.

## What this library covers

- Public, typed entity properties, including nullable values and backed enums.
- Manually supplied or database-generated primary keys.
- Inserts, explicit updates, fetches and deletes through a repository.
- Date and time values converted to UTC for storage.
- Lazy entity references and collections backed by junction tables.
- Schema snapshots, change planning and automatic application of safe migrations for SQLite and MySQL.

## Recommended reading order

1. [[Quick start guide]]
2. [[Defining entities]]
3. [[Primary keys and generated IDs]]
4. [[Working with repositories]]
5. [[Relations and collections]]
6. [[Schema migrations]]
7. [[WebEngine integration]]
8. [[Current limitations]]

## A small example

```php
use GT\Orm\Attribute\AutoIncrementPrimaryKey;
use GT\Orm\Entity;

class Student implements Entity {
    #[AutoIncrementPrimaryKey]
    public int $id;

    public function __construct(public string $name) {}
}
```

Once we have a database connection, we can create the table and start using it:

```php
use GT\Orm\Migration\OrmMigrator;
use GT\Orm\Repository;

(new OrmMigrator($database))->migrate(Student::class);
$repository = new Repository($database);
$student = $repository->insert(new Student("Ada"));

echo $student->id;
```

---

Let us put the connection and entity together in the [[Quick start guide]].
