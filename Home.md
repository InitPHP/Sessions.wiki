# InitPHP Sessions — Wiki

Welcome to the official documentation for **`initphp/sessions`** — a small,
framework-agnostic session manager that puts a fluent, exception-aware API in
front of PHP's native sessions, with **pluggable save handlers** so you can store
sessions wherever you like.

The package ships three building blocks:

| Type | Purpose |
| --- | --- |
| [`Session`](The-Session-Facade) | The facade you call (`Session::set(...)`, `Session::start()`). |
| [`AbstractAdapter`](Custom-Adapters) | Base class for save handlers; implement `read`/`write`/`destroy`. |
| [`AdapterInterface`](API-Reference#sinterfacesadapterinterface) | The contract — extends PHP's native `SessionHandlerInterface`. |

```bash
composer require initphp/sessions
```

```php
use InitPHP\Sessions\Session;

Session::createImmutable()
    ->start();

Session::set('username', 'admin')
    ->set('mail', 'admin@example.com');

echo Session::get('username', 'guest'); // 'admin'
```

## Start here

- **New to the package?** Read [Installation](Installation), then
  [Quick Start](Quick-Start).
- **Want the big picture?** Read [The Session Facade](The-Session-Facade).
- **Storing sessions somewhere specific?** See [Adapters](Adapters) and pick a
  backend.
- **Building login?** Read the [Authentication recipe](Recipe-Authentication).
- **Need a method signature?** The [API Reference](API-Reference) lists every
  public member.
- **Upgrading?** Read the [Migration Guide](Migration-Guide).

## What it does

- A **fluent facade** over `$_SESSION` and the `session_*()` lifecycle — readable
  reads, chainable writes, and predictable [exceptions](Exceptions) instead of
  raw warnings.
- **Six bundled adapters** behind one interface:
  [File](File-Adapter), [Redis](Redis-Adapter), [PDO](PDO-Adapter)
  (MySQL/PostgreSQL/SQLite), [Cookie](Cookie-Adapter) (encrypted, server-less),
  [Memcache/Memcached](Memcache-Adapter), and [MongoDB](MongoDB-Adapter).
- A tiny **extension point** — write your own handler by extending
  [`AbstractAdapter`](Custom-Adapters).
- Drops in alongside plain `$_SESSION`; it is a convenience layer, not a
  replacement.

## Adapter cheat-sheet

| Adapter | Stores in | Requires | Built-in expiry |
| --- | --- | --- | :---: |
| [File](File-Adapter) | Files in a directory | — | via `gc()` |
| [Redis](Redis-Adapter) | Redis | `ext-redis` | TTL |
| [PDO](PDO-Adapter) | SQL database | `ext-pdo` + driver | via `gc()` |
| [Cookie](Cookie-Adapter) | Encrypted client cookie | `initphp/encryption`, `ext-openssl` | cookie lifetime |
| [Memcache(d)](Memcache-Adapter) | Memcache/Memcached | `ext-memcached` or `ext-memcache` | TTL |
| [MongoDB](MongoDB-Adapter) | MongoDB | `ext-mongodb` | via `gc()` |

## Package metadata

- **License**: MIT
- **Minimum PHP**: 8.1 (tested on 8.1 – 8.4)
- **Runtime dependencies**: none (adapters pull in their own extensions)
- **Packagist**: [`initphp/sessions`](https://packagist.org/packages/initphp/sessions)
- **Source**: [github.com/InitPHP/Sessions](https://github.com/InitPHP/Sessions)
- **Issues**: [github.com/InitPHP/Sessions/issues](https://github.com/InitPHP/Sessions/issues)
- **Discussions**: [github.com/orgs/InitPHP/discussions](https://github.com/orgs/InitPHP/discussions)
- **Security**: [`SECURITY.md`](https://github.com/InitPHP/.github/blob/main/SECURITY.md)

If something in this wiki is unclear, ambiguous, or wrong, please
[open an issue](https://github.com/InitPHP/Sessions/issues/new) —
documentation fixes are reviewed eagerly.
