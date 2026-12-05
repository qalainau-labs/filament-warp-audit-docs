# Changelog

All notable changes to `qalainau/filament-warp-audit` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

## [1.2.0] - 2026-12-06

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.

## [1.1.1] - 2026-12-04

### Changed

- Export to CSV shows a notification when the download starts, with the file name and the number of changes, or says that no changes match the filters.

### Fixed

- The history page no longer fails with "Unknown column ''" when a recorded model has a polymorphic `morphTo` reference (`bookable_id`): such ids are shown as values instead of being looked up as a `belongsTo`.
- Labels in `attribute_labels` and `subject_labels` are translated when they are shown, so a key such as `'取引先'` follows the user's language through the app's JSON translations.

## [1.1.0] - 2026-12-03

### Added

- Restore confirmations warn when the record was changed again after the entry and mark those fields "Changed later".
- Record timelines show older history in a slide-over, 50 entries at a time, when the panel has no change history page (`auditLogPage(false)`) or the user cannot open it.
- CSV exports stop above 100,000 history entries with a warning to narrow the filters. Change the limit with `WarpAuditPlugin::make()->exportLimit()`.

### Changed

- History dates follow the current locale when the application uses Filament's default date-time format.
- Details label the origin of a change "Source" instead of "From", which the date filter also uses. Japanese and Chinese texts no longer put a space between numbers or names and the words around them (`312件`), the same as Filament's own translations; Traditional Chinese uses Taiwan's words for rows and one name for the history.
- The restore button now reads "Restore previous values", the same words as the restore operation in the history.

### Fixed

- An array in the change history URL filters (for example `?filters[causer_key][value][]=x`) no longer causes a server error; filter values that are not text are ignored.
- Restoring no longer overwrites an edit someone saved while the restore window was open: the record is read again with a row lock and restoring stops with a warning.
- CSV exports reload each chunk of 250 entries with one query instead of one query per entry.
- Operation properties in Details are shown under readable names (`operation_properties` translations, otherwise the key as a headline) instead of the raw key such as `rows`.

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
