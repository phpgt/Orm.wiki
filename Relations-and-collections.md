We can model a reference to another record with an entity-typed property, and a group of records with a typed collection.

## Entity references

```php
use GT\Orm\Entity;

class Lesson implements Entity {
    public function __construct(
        public int $id,
        public Student $student,
    ) {}
}
```

With the `Student` entity from the [[Quick start guide]], `Lesson::$student` maps to a column called `student_Student_id`. Its storage type follows the referenced primary key. A `?Student` property allows a null reference.

When planning the schema, pass all the entity classes involved:

```php
$migrator->migrate(Student::class, Lesson::class);
```

Schema generation creates a foreign-key reference in the column definition. Constraint enforcement depends on the database: in particular, the current MySQL generator uses inline `REFERENCES` rather than a separate foreign-key constraint, so we should not rely on it for enforced referential integrity. SQLite also needs foreign-key enforcement enabled on the connection. Cascade and delete/update actions are not configurable through Orm.

## Lazy loading

Fetching a lesson creates a lazy reference for its student. The referenced ID is available without loading the student's row. Accessing another property initialises the reference through a separate query:

```php
$lesson = $repository->fetch(Lesson::class, 1);
if($lesson !== null) {
    echo $lesson->student->id;
    echo $lesson->student->name;
}
```

This keeps cyclic relations manageable without eagerly loading an entire graph. It can still lead to many queries when traversing large collections; there is no batch or eager-loading API yet. Referenced records need to exist: missing lazy targets do not currently have a dedicated not-found exception.

## Typed collections

We use a `Collection` subclass instead of a persistent PHP array. The class declares its item type in an `@extends` PHPDoc tag:

```php
use GT\Orm\Collection;

/** @extends Collection<int, Student> */
class StudentList extends Collection {}
```

Its items must implement `Entity`. Here `Student` refers to our entity class; in a namespaced application we can import it with `use`, or use its fully qualified name in the tag.

```php
use GT\Orm\Entity;

class ClassGroup implements Entity {
    public function __construct(
        public int $id,
        public StudentList $students,
    ) {}
}
```

Orm generates `ClassGroup_students_Student`, with its own auto-incrementing `id`, an owner column `ClassGroup_id` and an item column `Student_id`. For self-referencing collections, the item column includes the property name to distinguish it from the owner column.

Include both the owner and item classes when migrating:

```php
$migrator->migrate(Student::class, ClassGroup::class);
```

## Writing the initial collection

```php
$student = $repository->insert(new Student("Ada"));
$group = new ClassGroup(1, new StudentList([$student]));
$repository->insert($group);
```

The item entity must have its primary key before the owner is inserted. Orm inserts junction rows with the owner; it does not insert the collection's item entities automatically. An uninitialised collection property is skipped during insertion.

Collections support iteration, counting and array access. Appending or removing items changes the PHP collection only. There is currently no repository API for persisting later membership changes, and `update()` rejects collection properties.

## Reading a collection

Fetched collection properties are initialised lazily. First use loads the junction rows in junction-ID order and creates lazy references for their items. The item data is loaded as we use it.

Junction tables allow duplicate owner/item pairs. They do not currently enforce pair uniqueness or provide inverse-relation synchronisation, cascade deletion or orphan removal.

---

Continue with [[Schema migrations]] to see how changes to these declarations are handled.
