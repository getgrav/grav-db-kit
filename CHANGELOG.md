# v1.0.8
## 12/10/2026

1. [](#bugfix)
    * `Lease::renew()` on MySQL and MariaDB returned false when the lease was renewed twice in the same second, because the server counts changed rows and the second write stored the same expiry. The lease was then forgotten, so the following `release()` did nothing and the row stayed until it expired. A renew that changes nothing now checks the row is still ours and keeps the lease

# v1.0.7
## 11/16/2026

1. [](#improved)
    * `JobRunner::run()` returns a `retrying` count beside `failed`: the jobs that threw on this pass but still have attempts left and went back on the queue with a backoff. `failed - retrying` is the number that just ran out, so a worker can exit non-zero only for those and stop reporting a network blip that goes through on its retry a minute later
2. [](#bugfix)
    * `JobQueue::oldestPendingAge()` (and with it `health()`'s `stale` flag) measured a job's wait from `created_at`, so a job queued with a delay looked that many minutes overdue the moment it came due. Affiliates' holds sweep, queued 15 minutes ahead, raised a stalled-queue alert on a healthy queue whenever a request checked in the seconds before the next cron tick. The wait is now measured from when the job became due: `run_after` for a delayed or retried job, `created_at` for one queued to run straight away

# v1.0.6
## 10/13/2026

1. [](#bugfix)
    * Works on PHP-FPM pools that disable `getmypid()` and `gethostname()`, a common hardening. The default lease owner (`KitOptions::owner()`) and `JobRunner::hostWorkerId()` called them directly, which is a fatal error when they are disabled, so every lease taken in a web request and the after-response job drain failed. They now go through the new `Support\Process`, which falls back to `0` and `unknown`. Nothing matches on either value, so the labels only get less telling [getgrav/grav-premium-issues#625](https://github.com/getgrav/grav-premium-issues/issues/625)

# v1.0.5
## 10/13/2026

1. [](#new)
    * `KitOptions::$mysqlStrict`: when it is on, every MySQL or MariaDB connection `ConnectionFactory` opens adds `STRICT_TRANS_TABLES` to its session `sql_mode` on connect (`PDO::MYSQL_ATTR_INIT_COMMAND`), unless a strict flag is already there. The server's other flags are kept, and other databases on the server are not touched. A persistent strict connection is filed under its own handle (`<key>+strict`), because the init command only runs when a handle is opened. Off by default

# v1.0.4
## 09/29/2026

1. [](#improved)
    * The `KitOptions` docblock no longer writes out the kit's unprefixed namespace in prose. Strauss leaves prose alone, so a plugin that checks its prefixed copy for leftover unprefixed names (Mailroom does) flagged it

# v1.0.3
## 09/29/2026

1. [](#new)
    * Persistent connections for MySQL, MariaDB and PostgreSQL: `persistent: true` in the config `ConnectionFactory::create()`, `mysql()` or `pgsql()` reads keeps the connection open in the PHP-FPM worker between requests. Off by default, and with it off the PDO is built exactly as before. SQLite ignores it. See `docs/persistent-connections.md`
    * `KitOptions::$persistentKey` (default: the namespace of the plugin's prefixed kit copy) and a `persistent_key` config override, so every plugin gets a persistent connection of its own
    * A kept connection is reset when it is picked up and nothing in the process still holds it: an open transaction is rolled back, PostgreSQL gets `DISCARD ALL`, and a PostgreSQL backend the server closed is replaced with a fresh connection. A second pickup while the first `Connection` is still held returns that same `Connection` (or the same PDO), so it never rolls back work in progress
    * README "Used by" section listing every package that depends on the kit
2. [](#improved)
    * Unit test that fails when kit SQL would leave session state on a connection (user variables, session settings, temporary tables, named locks)

# v1.0.2
## 09/23/2026

1. [](#bugfix)
    * `RateLimiter`'s opportunistic sweep only prunes the calling bucket. It worked out its cutoff from the calling window and then swept every bucket, so a busy one-minute bucket deleted an hourly bucket's current rows a couple of minutes into the hour and reset its count. `prune()` takes an optional bucket
    * `AdoptionTest` skips a plugin that already runs on the kit instead of failing on its missing in-tree classes

# v1.0.1
## 09/23/2026

1. [](#improved)
    * Composer package renamed to `getgrav/grav-db-kit` to match its GitHub home. The PHP namespace stays `TrilbyMedia\GravDbKit\`

# v1.0.0
## 09/23/2026

1. [](#new)
    * First release: the database layer shared by Trilby Media's Grav plugins, extracted from KahunaCart and Forum Pro
    * `Database\Connection` thin PDO wrapper with savepoint-based nested transactions that retry on busy and deadlock errors, `insertMany`, `syncIdentitySequence`, `upsert` and `isUniqueViolation`
    * SQLite, MySQL/MariaDB and PostgreSQL dialects (upsert, insert-returning-id, table/column/index probes, retryable and duplicate-key error classification)
    * `ConnectionFactory` with the SQLite contract (WAL, foreign keys, busy timeout, `synchronous=NORMAL`, deny-all `.htaccess` and `index.html` in the database directory)
    * Upgrade-only `Migrator`: per-step tracking, several migration directories in run order, migration-set fingerprint, one `require` per migration file per process
    * `KitTables` and `KitOptions` so every table name, the savepoint prefix, the lock owner and the lock TTL are the plugin's own
    * `Lease`, one implementation of the expiring database lock the migrator, queue drains and per-record locks share
    * `SchemaGuard::ensure()` with `auto`, `sqlite`, `sqlite-only` and `manual` policies, and `KvSchemaState` / `CallbackSchemaState` stores
    * `Schema\InfraTables` migration steps for the KV, jobs and rate-limit tables
    * `Support\KvStore`, `Support\RateLimiter` (fixed window, buckets, `RateLimitResult`), `Support\UnsubscribeSigner`, `Support\Clock` / `SystemClock`
    * `Events\EventSink`, `CompositeSink` (sink failures caught and reported, never thrown) and `NullSink`
    * `docs/packaging.md` and `tools/packaging-check`: the Strauss recipe each plugin uses to bundle a namespace-prefixed copy, with a harness proving two prefixed copies coexist in one PHP process
    * `Testing\EngineProvider`, `MigratedDatabase` (snapshot replay into in-memory SQLite), `SpySink` and `FrozenClock` for plugin test suites
    * CI on SQLite, MySQL and PostgreSQL
