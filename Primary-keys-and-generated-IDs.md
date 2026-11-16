Each entity used by a repository needs a primary key. Orm supports one non-nullable `int` or `string` key per entity.

## Manually supplied keys

If the first persistent property is named `id`, Orm infers it as the primary key. We supply its value before insertion:

```php
class Student implements \GT\Orm\Entity {
    public function __construct(
        public int $id,
        public string $name,
    ) {}
}
```

For another property name, we can declare the key explicitly:

```php
use GT\Orm\Attribute\PrimaryKey;

#[PrimaryKey]
public string $reference;
```

Inferring an `id` primary key does not enable auto-increment in Orm's metadata. Use the explicit attribute when the database should generate it.

## Database-generated IDs

```php
use GT\Orm\Attribute\AutoIncrementPrimaryKey;
use GT\Orm\Entity;

readonly class Student implements Entity {
    #[AutoIncrementPrimaryKey]
    public int $id;

    public function __construct(public string $name) {}
}
```

`AutoIncrementPrimaryKey` declares both the primary key and its generated behaviour. We do not need to add `PrimaryKey` as well.

The property must be public, non-static and a non-nullable `int`. It must be declared outside the constructor, without a PHP default or `DefaultValue` attribute.

## Why leave the ID outside the constructor?

Before insertion there is no generated ID. Keeping the property separate lets us create `new Student("Ada")` while `$id` remains uninitialised. Promoting it in the constructor would make it a constructor argument, and supplying a value or default would initialise it too early.

This is an Orm rule, rather than a general PHP restriction. It lets the ID keep its `int` type throughout its lifetime without using `null` or `0` to mean “not saved yet”. Reading it before insertion raises PHP's uninitialised property error.

On insertion, Orm leaves the ID out of the SQL, reads `lastInsertId()` and assigns the generated integer to the same entity after its write operation succeeds. An entity whose generated ID is already initialised cannot be inserted again.

## Schema generation and later changes

For new tables, MySQL uses `AUTO_INCREMENT`; SQLite uses `INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT`.

Adding or removing only the auto-increment attribute on an existing primary key is detected as a safe migration. MySQL modifies the column. SQLite rebuilds the table, copies existing IDs and other values, then replaces the original table. There is an integration test covering existing IDs `4` and `9`, followed by a generated ID of `10` after enabling auto-increment.

Changing which column is the primary key is treated as destructive and is not applied automatically. Composite keys, sequence configuration and custom generation strategies are not currently provided.

---

With our entity defined, we can start [[Working with repositories]].
