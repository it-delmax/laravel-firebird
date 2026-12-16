# laravel-firebird

[![Packagist version](https://img.shields.io/packagist/v/it-delmax/laravel-firebird)](https://packagist.org/packages/it-delmax/laravel-firebird)
[![Downloads](https://img.shields.io/packagist/dt/it-delmax/laravel-firebird)](https://packagist.org/packages/it-delmax/laravel-firebird)
[![License](https://img.shields.io/github/license/it-delmax/laravel-firebird)](LICENSE)

A Firebird database driver for Laravel 12 and 13. It adds a `firebird` connection to Laravel's database layer, so the query builder, Eloquent, migrations and the schema builder work against Firebird through PHP's `pdo_firebird` extension.

We use it in production at [Delmax](https://delmax.rs), against a Firebird 2.5 ERP database.

## Requirements

- PHP 8.2 or newer, with the `pdo_firebird` extension
- Laravel 12 or 13
- Firebird 1.5 or newer (see [Engine version](#engine-version))

## Installation

```bash
composer require it-delmax/laravel-firebird
```

Laravel registers `Firebird\FirebirdServiceProvider` through package discovery, so there is nothing else to add.

## Configuration

Add a connection to `config/database.php`:

```php
'firebird' => [
    'driver'         => 'firebird',
    'host'           => env('DB_HOST', 'localhost'),
    'port'           => env('DB_PORT', '3050'),
    'database'       => env('DB_DATABASE', '/var/lib/firebird/data/app.fdb'),
    'username'       => env('DB_USERNAME', 'SYSDBA'),
    'password'       => env('DB_PASSWORD', ''),
    'charset'        => env('DB_CHARSET', 'UTF8'),
    'role'           => env('DB_ROLE'),
    'engine_version' => env('DB_ENGINE_VERSION', '2.5'),
],
```

| Key | Meaning |
|---|---|
| `host`, `port` | Server address. Leave both out to open a local database file |
| `database` | Database path or alias on the server. Required |
| `charset` | Connection character set, for example `UTF8` or `WIN1250` |
| `role` | SQL role for the connection. Optional |
| `engine_version` | Firebird version, used to pick the SQL grammar. `version` works too |

### Engine version

The engine version decides how `limit()` and `offset()` are written in SQL:

| Version | Pagination SQL |
|---|---|
| 1.x | `FIRST n SKIP m` |
| 3.x | `OFFSET m ROWS FETCH FIRST n ROWS ONLY` |
| any other (2.5, 4, 5) | `ROWS m TO n` |

Set `engine_version` in the config. Without it, the package asks the server for its version as soon as the connection is created.

## Usage

The query builder and Eloquent work as with any other Laravel connection:

```php
use Illuminate\Support\Facades\DB;

$customers = DB::connection('firebird')
    ->table('CUSTOMERS')
    ->where('ACTIVE', 1)
    ->orderBy('NAME')
    ->limit(20)
    ->get();
```

> [!IMPORTANT]
> Table and column names are sent in double quotes, so they are case-sensitive. Firebird stores names that were created without quotes in upper case: write `table('CUSTOMERS')`, not `table('customers')`.

### Insert and get the ID

`insertGetId()` uses `INSERT ... RETURNING`, so the ID comes back in the same statement:

```php
$id = DB::connection('firebird')
    ->table('CUSTOMERS')
    ->insertGetId(['NAME' => 'Ana'], 'ID');
```

### Eloquent models with a generator

Extend `Firebird\Eloquent\Model` and name the generator in `$sequence`. When the key is empty, the model takes the next value from that generator before the insert:

```php
use Firebird\Eloquent\Model;

class Customer extends Model
{
    protected $connection = 'firebird';
    protected $table = 'CUSTOMERS';
    protected $primaryKey = 'ID';
    protected $sequence = 'GEN_CUSTOMERS_ID';
}
```

### Stored procedures

```php
DB::connection('firebird')->executeProcedure('RECALCULATE_STOCK', [$articleId, $warehouseId]);
```

This runs `EXECUTE PROCEDURE "RECALCULATE_STOCK" (?, ?)` with bound values. For a selectable procedure, query it directly:

```php
$rows = DB::connection('firebird')->select('SELECT * FROM STOCK_BY_WAREHOUSE(?)', [$articleId]);
```

### Stored functions

```php
$price = DB::connection('firebird')->executeFunction('CALC_PRICE', [$articleId, $customerId]);
```

This runs `SELECT "CALC_PRICE"(?, ?) AS VAL FROM RDB$DATABASE` and returns the value.

### Next value of a sequence

```php
$query = DB::connection('firebird')->query();

$next = $query->nextSequenceValue('GEN_CUSTOMERS_ID');      // NEXT VALUE FOR GEN_CUSTOMERS_ID
$next = $query->nextSequenceValue('GEN_CUSTOMERS_ID', 10);  // GEN_ID(GEN_CUSTOMERS_ID, 10)

// Without a name: the sequence a migration created for the table, here SEQ_USERS
$next = DB::connection('firebird')->table('users')->nextSequenceValue();
```

### Context variables

```php
$version = DB::connection('firebird')->query()->getContextValue('SYSTEM', 'ENGINE_VERSION');
```

This reads `RDB$GET_CONTEXT`, for example the engine version or a `USER_SESSION` variable.

## Migrations and the schema builder

Auto-increment columns get a sequence and a `BEFORE INSERT` trigger. For a table `users`, these are `SEQ_USERS` and `TR_USERS_BI`. Dropping the table through the schema builder drops the sequence as well.

```php
use Firebird\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::connection('firebird')->create('users', function (Blueprint $table) {
    $table->increments('id');
    $table->string('email')->unique();
    $table->timestamps();
});
```

On Firebird 3 and newer, call `$table->useIdentity()` to get `GENERATED BY DEFAULT AS IDENTITY` columns instead. For a temporary table, `$table->preserveRows()` adds `ON COMMIT PRESERVE ROWS`.

Sequences have their own methods on the schema builder:

```php
use Firebird\Schema\SequenceBlueprint;

$schema = Schema::connection('firebird');

$schema->createSequence('SEQ_ORDERS', function (SequenceBlueprint $sequence) {
    $sequence->startWith(1000);
});

$schema->sequence('SEQ_ORDERS', function (SequenceBlueprint $sequence) {
    $sequence->restart(1);
    $sequence->increment(5);
});

$schema->hasSequence('SEQ_ORDERS');
$schema->dropSequenceIfExists('SEQ_ORDERS');
```

## Lost connections

Laravel reconnects and retries a statement when the database connection was lost, but out of the box it does not recognise Firebird's messages for it. This package adds them: database shutdown, invalid request or database handle, connection lost and network read errors.

This matters for long-running processes such as queue workers and Octane. Without it, a worker whose connection was dropped overnight (for example by `gfix -shut`) fails on every query until it restarts. As in Laravel generally, there is no retry inside a transaction.

## Versions

| Version | Branch | Laravel | PHP |
|---|---|---|---|
| 2.x | `main` | 12, 13 | 8.2+ |
| legacy | `master` | 5.5 to 12 | 7.1+ |

The `master` branch keeps the old code for earlier Laravel versions. It is not maintained.

## Credits

The package started as [jacquestvanzuydam/laravel-firebird](https://github.com/jacquestvanzuydam/laravel-firebird). Simonov Denis continued it as [sim1984/laravel-firebird](https://github.com/sim1984/laravel-firebird) and added sequences, identity columns, `RETURNING` and the version-specific grammars. [Delmax IT](https://github.com/it-delmax) maintains this fork and ported it to Laravel 12 and 13.

## License

MIT. See [LICENSE](LICENSE).
