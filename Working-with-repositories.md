A `Repository` uses an existing `GT\Database\Database` connection. One repository can work with several entity classes.

```php
use GT\Orm\Repository;

$repository = new Repository($database);
```

The examples here use the `Student` entity from the [[Quick start guide]].

## Insert

```php
$student = $repository->insert(new Student("Ada"));
echo $student->id;
```

`insert()` returns the same entity. All ordinary persistent values must be initialised, except properties omitted for explicit SQL defaults. Generated IDs are assigned after insertion. There is no automatic insert-or-update decision: we choose the operation explicitly.

Related entities must already have their primary key values. Orm does not recursively insert a graph of new objects.

## Fetch one record

```php
$student = $repository->fetch(Student::class, 42);
$student = $repository->fetch(Student::class, "name", "Ada");
```

A single value matches the primary key. A field/value pair matches that column. `fetch()` returns the first matching entity, or `null` when no row matches.

## Fetch several records

```php
foreach($repository->fetchAll(Student::class) as $student) {
    echo $student->name;
}
```

`fetchAll()` returns a generator and supports the same matching forms. We can also pass `GT\SqlBuilder\Condition\Condition` objects to `fetch()`, `fetchAll()` and `delete()` for more involved conditions. Values in the simple matching forms are bound as parameters; column names should come from our application, rather than user input.

The convenience matching arguments accept integers and strings. For richer querying we can use conditions or the underlying Database and SqlBuilder libraries. The repository does not currently expose pagination or sorting arguments.

## Update explicitly

```php
$updated = $repository->update($student, [
    "name" => "Ada Lovelace",
]);
```

The change list uses PHP property names and values of the declared PHP types. `update()` creates and returns a replacement entity, preserving the original object. This is useful for readonly classes, and we should keep the returned reference.

Changing a public property ourselves does not trigger a database write. There is no automatic change tracking or `flush()` operation. Primary keys and collection properties cannot be updated through the change list; entity references can be replaced with another entity or, for nullable references, `null`.

## Delete

```php
$deleted = $repository->delete(Student::class, $student->id);
```

The return value is the number of affected rows. The matching forms are the same as fetching. At least one non-empty match condition is required. Calling `delete(Student::class)` without criteria raises `InvalidArgumentException`.

Deletion does not automatically clean up junction rows or related entities. Database constraints may reject a delete where dependent rows exist.

## Repository cache

Primary-key fetches can reuse an entity cached in that repository instance. Inserts, fetches and updates populate the cache when the entity's ordinary properties are initialised. Successful deletes clear the cached entries for that entity class.

The cache is local to the repository, and SQL run elsewhere does not invalidate it. When we need to observe external changes, we can use a new repository instance. Existing object references also keep their old values after a replacement update.

## Transactions

Insert and update operations use a transaction when there is not already one on the connection. Insertion includes the entity row and its initial junction rows. When we supply an outer transaction, we are responsible for committing or rolling it back.

---

Next, [[Relations and collections]] shows how we connect our entities.
