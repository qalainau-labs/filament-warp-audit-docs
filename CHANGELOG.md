# Changelog

All notable changes to `qalainau/filament-warp-audit` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

## [1.0.1] - 2026-12-03

### Fixed

- `WarpAudit::operationLabels()` with closures, as shown in the README, no longer stops `php artisan config:cache` and `php artisan optimize` ("Call to undefined method Closure::__set_state()"). The names are kept in memory instead of the configuration; `operation_labels` in the config file still works for plain strings.

## [1.0.0] - 2026-12-03

### Added

- Recording is off until `WARP_AUDIT_ENABLED=true`. Installing the package, on its own or in Warp Suite, changes nothing until then; when it is on and the history table is missing, writes stop with an `AuditTableMissingException` that says to run `php artisan migrate`.
- Change history recorded on the database connection: Eloquent writes and query builder `insert`, `insertGetId`, `insertOrIgnore`, `update`, `delete`, `upsert`, `increment` and `decrement`, with no trait on your models. History rows are written in the same transaction as the change.
- `WarpAudit::operation()` to group the rows changed by one user action under a translated name and properties, `WarpAudit::operationLabels()`, `WarpAudit::currentOperationId()` and `WarpAudit::withoutRecording()`.
- The change history page (`Pages\AuditLog`) with filters by actor, type, event, dates and operation, field-by-field differences and the source of each change.
- `AuditTimeline` schema component and `AuditHistoryAction` for a record's own history.
- Restore of previous values, with permission and tenant checks when the action runs (`canRestoreUsing()`). The primary key, tenant ownership columns and attributes that are not mass assignable are never restored.
- Streaming CSV export of the filtered history, with formula escaping (including cells that start with a tab or line break) and a UTF-8 BOM for Excel.
- Readable names taken from resource forms, table columns, enums, relations and translations, for fields, values, types and records.
- Tenant-scoped history for Filament tenancy and Warp SaaS, with integer and UUID keys, and `WarpAudit::resolveTenantUsing()`.
- Secret fields left out of the history (`$hidden`, `ignored_attributes`, columns ending in `token`, `secret` or `password` through `ignored_attribute_suffixes`, `auditIgnoredAttributes()`).
- `warp-audit:prune` to remove entries older than `keep_days`.
- Translated operation names for the Warp plugins that group their writes.
- Interface in 10 languages: English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Simplified and Traditional Chinese.
- Guidelines and a development skill for Laravel Boost.
