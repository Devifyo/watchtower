# Changelog

All notable changes to `devifyo/watchtower` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Upgrade

- Run `php artisan migrate` after updating: a new migration makes
  `job_records.uuid` unique, and job recording depends on it. Until it runs,
  job writes fail silently on PostgreSQL and SQLite, and add duplicate rows on
  MySQL. Apps that published Watchtower's migrations must publish them again.

### Fixed

- A job is stored once even when the dispatcher and a worker record it at the
  same instant, and a late `JobQueued` no longer moves a finished job back to
  "queued". With several workers, jobs used to leave duplicate rows stuck at
  "processing" or "queued", which pruning never removes. A migration collapses
  existing duplicates and makes `uuid` unique.

## [1.1.0] - 2026-09-23

### Added

- Laravel 13 support; the test matrix now covers PHP 8.4 and 8.5. (#1)

### Fixed

- Durations are always stored as non-negative values. Carbon 3 returns signed
  diffs, which MySQL rejected for the unsigned `duration_ms` column. (#2)
- Queue workers and artisan commands now write metrics inline even when
  `writes.after_response` is on, so jobs no longer sit at "processing" until the
  worker restarts. (#3)
- The schedule dashboard now discovers tasks registered via `withSchedule()` /
  `routes/console.php` (Laravel 11+) and the legacy `Console\Kernel::schedule()`
  style during HTTP requests. (#4)

## [1.0.2] - 2026-06-18

### Fixed

- Setup screen: long migration output and file paths no longer overflow the
  card. The monospace output/trace block (`.wt-output`) is now styled globally
  with proper line wrapping instead of relying on per-view scoped styles.

## [1.0.1] - 2026-06-18

### Added

- **In-dashboard database setup** — when Watchtower's tables are missing, the
  dashboard now shows a "Set up database" screen with a one-click button that
  runs only Watchtower's migrations (great for first run and multi-tenant apps).
  New endpoints: `GET /api/setup/status` and `POST /api/setup/migrate`.

### Changed

- A missing-tables error now renders a clear, actionable message naming the
  database connection, instead of leaking a raw SQL exception to the dashboard.

### Fixed

- Multi-tenant footgun where the default connection switches per request: set
  `WATCHTOWER_DB_CONNECTION` to a stable central connection (now documented).

## [1.0.0] - 2026-06-18

### Added

- **Schedule monitoring** — tracks every scheduled task, records run history, and
  detects missed runs. Includes a "run now" action to trigger a scheduled command
  on demand from the dashboard.
- **Queue monitoring** — driver-agnostic monitoring of queues, jobs, and failures
  with native single and bulk retry of failed jobs.
- **Exception tracker** — built-in capture of application exceptions with fingerprint
  grouping of similar errors plus resolve and reopen workflows.
- **Production safety** — after-response writes to stay off the request hot path,
  configurable sampling, payload truncation, an optional separate database
  connection, and retention pruning of old records.
- **Alerts** — optional notifications for missed schedules, queue failures, and new
  or reopened exceptions.
- **Dashboard** — a compiled Vue single-page dashboard shipped with the package.

[Unreleased]: https://github.com/Devifyo/watchtower/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/Devifyo/watchtower/compare/v1.0.2...v1.1.0
[1.0.2]: https://github.com/Devifyo/watchtower/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/Devifyo/watchtower/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/Devifyo/watchtower/releases/tag/v1.0.0
