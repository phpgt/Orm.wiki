We describe each record with a class implementing `GT\Orm\Entity`. The interface has no methods to implement: the public properties describe the persistent data.

## Properties and table names

Orm maps public, non-static properties, including inherited properties and promoted constructor properties. Private, protected and static properties are not persistent.

The table name is the class's short name. For example, `App\Entity\Student` maps to `Student`. Scalar column names match the PHP property names. There is currently no table or column renaming attribute, so we should avoid entity classes with the same short name.

Each persistent property needs one named PHP type. Nullable forms such as `?string` are supported; general union and intersection types are not. Arrays, `mixed`, arbitrary value objects and unbacked enums are not supported persistent types.

## Supported values

| PHP type | SQLite column | MySQL column |
| --- | --- | --- |
| `string` | `text` | `text` |
| `int` | `integer` | `int` |
| `float` | `real` | `double` |
| `bool` | `integer` | `boolean` |
| Date and time types | `text` | `datetime(6)` |
| String-backed enum | `text` | `text` |
| Integer-backed enum | `integer` | `int` |

Nullability follows the PHP declaration. Entity and collection properties have their own mappings, covered in [[Relations and collections]].

## Date and time values

We can declare `DateTime`, `DateTimeImmutable` or `DateTimeInterface` properties:

```php
public DateTimeImmutable $createdAt;
public ?DateTime $lastSeenAt;
```

On writing, Orm converts the value to UTC and stores `Y-m-d H:i:s.u`, preserving microseconds. On reading, it reconstructs the declared date and time class. A `DateTimeInterface` property is hydrated as `DateTimeImmutable`.

The instant is preserved, but the original timezone name or offset is not stored. Values without a timezone in the database are interpreted as UTC. Date and time subclasses are also recognised; hydration constructs them with the stored date string, so their constructors need to accept it.

## Backed enums

```php
enum StudentStatus: string {
    case ACTIVE = "active";
    case ARCHIVED = "archived";
}
```

A property typed as `StudentStatus` stores the case's backing value. Fetching the record converts it back into an enum case. The column uses the enum's backing type rather than a native SQL enum constraint.

## PHP defaults and SQL defaults

PHP defaults belong to our objects. They are not automatically copied into the database schema.

```php
use GT\Orm\Attribute\DefaultValue;

#[DefaultValue("pending")]
public string $status = "new";
```

Here a newly constructed object uses `"new"`, while a database insert that omits the column uses `"pending"`.

When inserting an entity, Orm omits an uninitialised property if it has an explicit SQL default. It does not immediately read that generated value back into the object. We can fetch the record afterwards to obtain it. Other ordinary properties must be initialised before insertion; a nullable declaration alone does not initialise a PHP property to `null`.

`DefaultValue` accepts literal boolean, integer, float, string or null values, validated against the property type. Null requires a nullable property. Date and time defaults are strings; SQL expressions such as `CURRENT_TIMESTAMP` are not supported as expressions. Enum defaults use the backing value. Relations and collections cannot have SQL defaults.

## Constructors and readonly entities

Constructors are useful when we create new entities ourselves. When fetching rows, Orm creates objects without calling their constructors and hydrates their properties directly. Constructor validation and side effects therefore do not run during fetching.

Readonly entities are supported. Repository updates return replacement objects rather than changing existing ones.

---

Continue with [[Primary keys and generated IDs]] to choose how records are identified.
