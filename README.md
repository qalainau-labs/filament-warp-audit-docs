# Warp Audit

**A complete change history for Filament: who created, changed or deleted each record, and what the values were before and after — including the bulk writes that model-event loggers miss. `query()->update()`, bulk `insert()` and `upsert()` are recorded too, because Warp Audit listens on the database connection, not on model events.**

![Change history page listing a bulk "Raise by 10%" as one named operation of 10 rows, with the old and new total of each invoice.](https://raw.githubusercontent.com/qalainau-labs/filament-warp-audit-docs/main/art/history.png)

<a href="https://demo.warpui.com/audit"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-audit-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/audit" width="592"></a>

Raise the prices of a whole table in one bulk action, import a batch of customers, restore a value and export the history to CSV at **[demo.warpui.com/audit](https://demo.warpui.com/audit)**. No sign-up needed; every visitor gets their own sample company.

When an auditor, a customer or your own team asks "who changed this price, and when?", most Laravel activity logs can only answer for changes made through Eloquent model events. A bulk action written with `Invoice::query()->whereKey($ids)->update([...])`, an import that uses `insert()`, or a sync that uses `upsert()` fires no model events, so those changes leave no trace. Warp Audit records them all, with no trait on your models: install it, set `WARP_AUDIT_ENABLED=true`, and every create, update and delete on your discovered models is kept with the person, the time, the old and new values and the operation that caused it.

```php
use Qalainau\FilamentWarpAudit\WarpAuditPlugin;

return $panel->plugin(WarpAuditPlugin::make()); // a "Change history" page in the panel
```

- [Features](#features)
- [Installation](#installation)
  - [Turn recording on](#turn-recording-on)
  - [AI coding assistants (Laravel Boost)](#ai-coding-assistants-laravel-boost)
- [Usage](#usage)
- [Recording](#recording)
- [What is not recorded](#what-is-not-recorded)
- [Automatic names](#automatic-names)
- [Tenancy](#tenancy)
- [Permissions](#permissions)
- [Configuration](#configuration)
- [Custom connections](#custom-connections)
- [Retention](#retention)
- [Performance](#performance)
- [Comparison](#comparison)
- [Security](#security)
- [Translations](#translations)
- [Testing](#testing)
- [Requirements](#requirements)
- [Support](#support)
- [License](#license)
- [More from Warp](#more-from-warp)

## Features

- Eloquent and query builder writes, including bulk updates, inserts, deletes and upserts.
- One operation can group multiple records under a translated name.
- Labels from resource forms, enums, relations and model conventions.
- Tenant scoped history, field differences, record timelines, restore and streaming CSV export.
- Audit entries commit or roll back with the original write.
- Filament colors, light and dark mode, and translated interface strings.

## Installation

Requires PHP 8.3+, Laravel 12+ and Filament 5.9+.

```bash
composer require qalainau/filament-warp-audit
php artisan migrate
php artisan filament:assets
```

`php artisan migrate` creates the history table from the package. To keep the migration in your own `database/migrations` instead, run `php artisan vendor:publish --tag=filament-warp-audit-migrations` first.

### Turn recording on

Recording is **off** until you turn it on. Add this line to `.env`:

```dotenv
WARP_AUDIT_ENABLED=true
```

Run the migration before you turn it on: if recording is on and the history table is missing, every recorded write stops with an `AuditTableMissingException` that tells you to run `php artisan migrate`. Warp Audit never drops history silently.

Why off by default: Warp Audit records on the database connection, so once it is on, it sees every write to your models — in web requests, Livewire updates, queued jobs, scheduled tasks and Artisan commands alike, whether or not a panel is involved. Installing the package (on its own or as part of Warp Suite) does not change your application until you say so. While it is off:

- the database connections are your own, unchanged, and nothing is written to the history table;
- `WarpAudit::operation()` and `WarpAudit::withoutRecording()` simply run the callback and return its result, so other packages can call them without checking;
- the change history page, if you registered it, says that recording is off.

The switch is read when the application boots (it is `enabled` in `config/warp-audit.php`). Setting it with `config()` at runtime cannot turn recording on; use `WarpAudit::withoutRecording()` to pause it for part of a request or job.

Register the plugin in each panel provider:

```php
use Qalainau\FilamentWarpAudit\WarpAuditPlugin;

return $panel->plugin(
    WarpAuditPlugin::make()
        ->navigationGroup('Administration')
        ->navigationSort(10)
);
```

Schedule pruning in `routes/console.php`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('warp-audit:prune')->daily();
```

After updating the package, run `php artisan filament:assets` again.

### AI coding assistants (Laravel Boost)

The package includes guidelines and a development skill in `resources/boost`. Select `qalainau/filament-warp-audit` when running `php artisan boost:install`.

## Usage

### Change history page

![Details window for one changed row, showing the before and after value of each field, the screen it came from and the operation name.](https://raw.githubusercontent.com/qalainau-labs/filament-warp-audit-docs/main/art/details.png)

The plugin registers `Pages\AuditLog`. It shows the date, actor, operation name and row count, event, type, record and a summary of changed fields. Filter by actor, type, event, date range or operation ID. Details show each field's previous and new value, the source and operation properties, with a link to other rows in the operation.

Use `WarpAuditPlugin::make()->auditLogPage(false)` to omit the page. The record timeline still offers older history: when the list page is unavailable, **Show older entries** opens a slide-over with 50 older entries at a time. **Load older changes** continues from the last displayed entry. These windows follow the same access and tenant checks and do not offer restoration.

### Record timeline

![AuditTimeline on an invoice page, listing each change to that record with a Restore previous values link.](https://raw.githubusercontent.com/qalainau-labs/filament-warp-audit-docs/main/art/timeline.png)

Place the schema component on a record's view or edit page:

```php
use Qalainau\FilamentWarpAudit\Infolists\AuditTimeline;

return $schema->components([
    // Your existing fields or entries...
    AuditTimeline::make()->limit(20),
]);
```

Entries are newest first and restricted to that record and the current tenant. The older entries link opens the history page with record filters.

### History action

Add a header or table action to show the same timeline in a slide-over:

```php
use Qalainau\FilamentWarpAudit\Actions\AuditHistoryAction;

protected function getHeaderActions(): array
{
    return [AuditHistoryAction::make()];
}
```

### Restore

![Confirmation window that shows the current value and the value after restoring before anything is written.](https://raw.githubusercontent.com/qalainau-labs/filament-warp-audit-docs/main/art/restore.png)

Update entries offer **Restore previous values** when the current user can edit the subject. Confirmation shows the current values and the values to restore. Permissions and tenant ownership are checked again when the action executes. The model is saved with `forceFill()->save()` inside a `warp-audit.restore` operation, which creates a new history entry. Hidden and ignored attributes are excluded again, and so are the primary key, tenant ownership columns and attributes that are not mass assignable (`$fillable` / `$guarded`), so restoring cannot move a record to another tenant or change a column such as `role` that your forms do not let users edit. When nothing restorable is left, the action is not offered. Created or deleted records cannot be restored.

The confirmation marks fields changed again since the selected entry and warns that restoring will overwrite those later changes. When you submit, the subject is read again with a row lock in a transaction on its connection. If any restorable value changed while the window was open, restoration stops with a warning; reopen the window to review the current values. Empty or missing confirmation fingerprints also stop restoration. Direct calls to `RestoreAuditAction::restore($entry)` remain compatible; pass a second fingerprint argument from `Presenter::fingerprint($entry, $subject)` to enable the same check.

### CSV

**Export to CSV** streams the current filtered rows with `lazy()` in bounded chunks. Each changed field gets one CSV line. The UTF-8 BOM supports Excel; translated headings follow the current locale. Cells beginning with `=`, `+`, `-` or `@` are prefixed with an apostrophe. Hidden and ignored fields are removed again at export time. Each chunk reloads up to 250 entries in one tenant-scoped query and skips entries that have disappeared.

Exports allow at most 100,000 history entries (each may produce several CSV lines). If the filtered count exceeds the limit, a warning asks you to narrow the filters and no file is downloaded. Configure the limit per panel:

```php
WarpAuditPlugin::make()->exportLimit(50000);
```

`getExportLimit()` returns the configured entry limit. The export confirmation shows this limit.

## Recording

Discovered models require no trait. Models are found in `app/Models`, installed Warp packages, the morph map and the configured model list. The history keeps the raw old and new values, actor name at the time, subject title, source, operation UUID and optional operation name and properties.

Eloquent and query builder `insert`, `insertGetId`, `insertOrIgnore`, `update`, `delete`, `upsert`, `increment` and `decrement` are recorded. Updates with no relevant differences create no history entry.

Audit entries store the operation UUID in `operation_key`, the actor identifier in nullable `causer_key`, and the record identifier in `subject_key` (up to 64 characters). These are historical identifiers without foreign keys, so they remain after the actor or record is deleted. `tenant_id` and `tenant_type` continue to identify tenant ownership. The public `WarpAudit::currentOperationId()` API is unchanged.

### Group one operation

Applications and other packages can name one operation:

```php
use Qalainau\FilamentWarpAudit\WarpAudit;

WarpAudit::operation('invoices.issue', function () use ($invoices) {
    foreach ($invoices as $invoice) {
        $invoice->update(['status' => 'issued']);
    }
}, ['rows' => count($invoices)]);

WarpAudit::operationLabels([
    'invoices.issue' => fn () => __('Issue invoices'),
]);
```

Call `operationLabels()` in a service provider's `boot()`. The names are kept in memory, not in the configuration, so closures work with `php artisan config:cache` and `optimize`.

Each outer `operation()` gets a fresh UUID. Nested operations join the outer operation and keep its name. Properties are stored on its first history row only. Details shows each property under the translation `warp-audit::audit.operation_properties.<key>` when it exists (publish the package's translations to name your own keys), otherwise as a headline of the key ('batch_id' → 'Batch Id'). On completion or exception, the previous request/job/command context is restored. Ambient writes before and after an explicit operation share their own context.

A package can integrate without requiring Warp Audit:

```php
$save = fn () => $this->saveRows($rows);

return class_exists(\Qalainau\FilamentWarpAudit\WarpAudit::class)
    ? \Qalainau\FilamentWarpAudit\WarpAudit::operation('warp-sheet.save', $save)
    : $save();
```

`WarpAudit::currentOperationId()` returns the current UUID after recording begins. Use `WarpAudit::withoutRecording(fn () => ...)` to pause recording within a callback, including nested callbacks.

### Secret fields

Timestamps, configured `ignored_attributes`, columns whose name ends in one of `ignored_attribute_suffixes` (`token`, `secret`, `password` by default, so `invite_token` and `webhook_secret` are left out), the model's `$hidden`, attributes hidden on the saved instance and the model's optional `auditIgnoredAttributes(): array` are never included in recorded differences. On creation, the primary key and tenant fields are omitted too. Do not put secrets into operation properties: these are application supplied metadata.

## What is not recorded

- Raw SQL, including `DB::statement()` and `DB::update('update ...')`.
- Database side `ON DELETE CASCADE`, `truncate()`, `insertUsing()`, `insertOrIgnoreUsing()` and `updateFrom()`.
- Query builder writes on a table with an alias, such as `DB::table('invoices as i')`.

A bulk `insert()` of rows without their primary key records each row's values, but not which record it became: the database assigns auto-increment keys after the statement, so those entries have an empty record key (and no record link or timeline). Give the rows their keys (for example UUIDs), or create them with `create()` or `insertGetId()`, when each new row must be traceable.
- Tables without discovered models, infrastructure tables, configured exclusions and Warp bookkeeping models excluded by default.
- Writes while recording is disabled or paused.

Warp Sheet moved its writes to the query builder in December 2026, allowing those writes to be captured by this connection based approach. This does not make raw SQL from other packages observable.

## Automatic names

Names are resolved when history is displayed; stored differences keep their original values.

Field label precedence:

1. Model `auditAttributeLabels(): array`.
2. `attribute_labels` configuration (model class => field => label, or field => label).
3. Current panel resource form labels.
4. Resource table column labels.
5. `validation.attributes.<field>` translations.
6. The field name in headline form, dropping a trailing `_id`.

Values use enum casts implementing Filament `HasLabel`, localized booleans, dates in the panel timezone, belongs-to record names, grouped decimal/money amounts, JSON arrays and text limited to 120 characters. Related records for one page are fetched together with `whereIn`; missing relations show the translated deleted-record marker.

History dates use the panel timezone. With Filament's default `M j, Y H:i:s` format, non-English locales use Carbon's `ll LTS` order (for example `2026年12月2日 15:27:00` in Japanese). English keeps the existing format. A format supplied by your app through `Table::configureUsing()` takes precedence:

```php
Table::configureUsing(fn (Table $table) => $table->defaultDateTimeDisplayFormat('Y-m-d H:i'));
```

Type names use resource `getModelLabel()`, model `auditLabel()`, `subject_labels`, Warp subject translations by table/class name, then the class name in headline form.

Record names use model `auditTitle()`, resource `getRecordTitle()`, the first two available `name`, `title`, `number`, `code`, `subject`, `email` values, then `#id`. The stored title remains available after deletion. Actor names use Filament `HasName`, then a loaded `name`, then a loaded `email`.

## Tenancy

Recording resolves ownership in this order:

1. `WarpAudit::resolveTenantUsing()` when configured.
2. Warp SaaS row ownership; the tenant table itself belongs to its own key.
3. Filament's current tenant.
4. `null` for an application without tenancy.

```php
WarpAudit::resolveTenantUsing(
    fn (string $table, array $row, ?\Illuminate\Database\Eloquent\Model $model): ?string
        => isset($row['company_id']) ? (string) $row['company_id'] : null
);
```

Integer and UUID keys are supported. Warp SaaS writes are persisted under the row's tenant. Reads use `AuditEntry::forCurrentTenant()` with the current Warp SaaS or Filament tenant. A panel without tenancy sees all history. Details, restoration, timelines and exports reapply tenant scoping to server side queries.

## Permissions

By default, a defined `viewWarpAudit` Gate controls history access; otherwise an authenticated user allowed into the current panel can access it.

**Decide who can read the history before you go live.** The history shows the old and new values of every recorded field of every model in the tenant, including fields and models that a user cannot open through your resources (for example cost prices or salaries). Without a `viewWarpAudit` Gate or `canAccessUsing()`, everyone who can enter the panel can read and export it.

```php
WarpAuditPlugin::make()
    ->canAccessUsing(fn ($user): bool => $user->is_admin)
    ->canRestoreUsing(fn ($record, $user): bool => $user->can('update', $record));
```

Without a restore override, the current panel resource's `canEdit($record)` is used when that resource exists; otherwise `Gate::allows('update', $record)` applies. Both opening confirmation and executing restoration require permission.

## Configuration

```bash
php artisan vendor:publish --tag=filament-warp-audit-config
```

| Key | Default | Purpose |
| --- | --- | --- |
| `enabled` | `env('WARP_AUDIT_ENABLED', false)` | Turn recording on. Read when the application boots; see [Turn recording on](#turn-recording-on). |
| `table` | `warp_audit_entries` | History table; align the migration before running it. |
| `drivers` | sqlite, mysql, mariadb, pgsql, sqlsrv | Register auditing connection resolvers. |
| `model_paths` | `app_path('Models')` | Directories to discover models. |
| `models` | `[]` | Explicit model classes outside discovery paths. |
| `except` | `[]` | Model class or table => exclusion reason. |
| `warp_defaults` | `true` | Exclude Warp bookkeeping tables and counters. |
| `ignored_attributes` | See below | Secret attribute names excluded globally. |
| `ignored_attribute_suffixes` | `['token', 'secret', 'password']` | Columns ending in one of these are excluded too. |
| `attribute_labels` | `[]` | Override field labels. |
| `subject_labels` | `[]` | Model class => type label. |
| `operation_labels` | `[]` | Operation name => string. For translated names, use `WarpAudit::operationLabels()` with closures in a service provider instead: a closure in a config file stops `php artisan config:cache`. |
| `keep_days` | `365 * 7` | Retention period in days. |

Default ignored attributes: `password`, `remember_token`, `token`, `token_hash`, `access_token`, `refresh_token`, `secret`, `api_key`, `two_factor_secret`, `two_factor_recovery_codes`. `created_at` and `updated_at` are always ignored.

Panel settings are `auditLogPage(bool)`, `navigationGroup(string|Closure|null)`, `navigationSort(?int)`, `exportLimit(int)`, `canAccessUsing(Closure)` and `canRestoreUsing(Closure)`.

## Custom connections

Existing application connection resolvers are preserved. If your application already provides a connection class, add the auditing trait to that class:

```php
use Illuminate\Database\MySqlConnection;
use Qalainau\FilamentWarpAudit\Database\Concerns\AuditsQueries;

class ApplicationConnection extends MySqlConnection
{
    use AuditsQueries;
}
```

Keep your existing `Connection::resolverFor()` registration. Audited writes and history use the same connection and transaction. Exceptions while recording, including exceptions while resolving names, roll back the application write as well: a write cannot succeed while silently losing its history.

## Retention

`warp-audit:prune` removes entries older than `keep_days` in batches of 1,000. Override it for one run with `php artisan warp-audit:prune --days=365`.

## Performance

Every recorded write costs a few extra queries inside the same transaction: one read of the rows before the write
(update, delete, upsert), one read after an update, and one insert of the history rows (500 per statement). Reads, and
writes to tables that are not recorded, cost nothing.

Measured on a MacBook (Apple silicon) with the development app's `php artisan audit:benchmark --rows=120 --imports=300
--repeat=7`: the median of 7 runs, each rolled back, with and without recording.

| Write | SQLite | MySQL 8.4 |
|---|---|---|
| 120 rows saved one by one with Eloquent (a spreadsheet save) | 15 → 43 ms (2.8×) | 23 → 68 ms (3.0×) |
| 120 rows changed by one query builder `update()` | 0.3 → 4.1 ms (13×) | 0.6 → 6.1 ms (11×) |
| 300 rows created one by one with Eloquent (an import) | 28 → 73 ms (2.6×) | 48 → 103 ms (2.2×) |
| 300 rows created by one query builder `insert()` | 1.2 → 10 ms (8.7×) | 2.9 → 16 ms (5.7×) |

The ratio of a single bulk statement looks large because the statement alone is very fast; in absolute terms, saving
120 rows or importing 300 rows takes about 28–56 ms longer. Run the same command against your own database before
recording very large batch jobs, and wrap jobs that must not be recorded in `WarpAudit::withoutRecording()`.

## Comparison

| | Warp Audit | spatie/laravel-activitylog and the Filament plugins built on it |
| --- | --- | --- |
| Bulk `query()->update()`, `insert()`, `upsert()`, `delete()` | **Recorded, row by row** | Not recorded: no model events fire |
| Setup on each model | None (models are discovered) | `LogsActivity` trait and options on each model |
| Recording entry point | The database connection | Model events and explicit `activity()` calls |
| History stays consistent with the data | Written in the same transaction; a failed history write rolls back the change | Written after the event |
| One user action that changes many rows | Grouped under one named operation | Separate entries, or batches you open yourself |
| Field and value names | Taken from your resource forms, enums and relations | Raw attribute names and values |
| Filament interface | History page, record timeline, restore, CSV export | Depends on the plugin |
| Tenancy | Filament tenancy and Warp SaaS, automatic | Your own scoping |
| Scope | Data change history | General activity logging (logins, custom events…) |

If you also need to log events that are not data changes, such as sign-ins or exports, keep using an activity log for those; Warp Audit covers the data.

## Security

History can contain sensitive business data. Restrict access with `canAccessUsing`, use tenant scopes in custom queries and keep secrets in `$hidden` or ignored attributes. Details, timelines, restores and CSV reapply current hidden/ignored settings. CSV formula escaping applies to all cells. Blade output is escaped; the package adds no inline script or native event handler.

## Translations

Strings are provided in 10 languages in `resources/lang` (en, ja, de, fr, es, it, pt_BR, ko, zh_CN, zh_TW). Publish them with `php artisan vendor:publish --tag=filament-warp-audit-translations`. Locale follows the application; operation and subject labels are translated at display time.

## Testing

Run `vendor/bin/pest` and `vendor/bin/phpstan analyse`. SQLite in memory is the default. Use `WARP_AUDIT_TEST_DB=mysql`, `mariadb` or `pgsql`. `WARP_AUDIT_TEST_DATABASE` selects the disposable test database. Tests cover recording, operation boundaries, labels, tenant isolation, permissions, restore, CSV and relation query counts.

Build the CSS with `npm run build`. The distributed stylesheet is registered through Filament's asset registry with a content hash.

## Requirements

- PHP 8.3+
- Laravel 12 or 13
- Filament 5.9 or later
- SQLite, MySQL 8.0+, MariaDB 10.11+ or PostgreSQL 14+ (a recording connection is also supplied for SQL Server, which is not in the test matrix)

The interface is in English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese (simplified and traditional).

### Tested on

Before each release, the full test suite runs on PHP 8.3, 8.4 and 8.5 × Laravel 12 and 13 × SQLite, MySQL, MariaDB and PostgreSQL, with each database at its newest and its oldest supported version. A version is released only when every combination passes.
[See the results for each release](https://github.com/qalainau-labs/filament-warp-audit-docs/tree/main/test-runs).

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

## Support

Questions before or after buying: [warpui.com/support](https://warpui.com/support?plugin=audit).

## License

Warp Audit is a commercial plugin. See [LICENSE.md](LICENSE.md).

## More from Warp

Explore the [Warp Filament plugins](https://warpui.com).

## Other audit packages (owen-it, spatie)

During a grouped write, Warp adds hidden Laravel Context under `warp_change`:
`['id' => string (UUID), 'source' => string, 'meta' => array]`. Metadata contains
only scalars, null, and lists of scalars or null. The context is available while
the operation runs, including model events, and is removed in `finally` even if
it throws. Nested operations keep the outer operation's ID and source.
No audit dependency is required; without a listener, this does not change your
records or the interface.

For **owen-it/laravel-auditing**, add this method to your Auditable model:

```php
public function generateTags(): array
{
    $change = \Illuminate\Support\Facades\Context::getHidden('warp_change');

    return $change ? ['warp:'.$change['source'], 'warp-change:'.$change['id']] : [];
}
```

For **spatie/laravel-activitylog**, add this listener in `AppServiceProvider::boot()`:

```php
\Spatie\Activitylog\Models\Activity::saving(function ($activity) {
    if ($change = \Illuminate\Support\Facades\Context::getHidden('warp_change')) {
        $activity->batch_uuid ??= $change['id'];
        $activity->properties = $activity->properties->put('warp', $change);
    }
});
```

Laravel also copies hidden Context to queued jobs dispatched inside the operation.
When Warp Audit is installed, the same ID is used for its `operation_key`.

All 16 existing integration points listed in `audit/docs/integration-points.md`
use `AuditOperation` and expose this context. Table paste/fill and Shift auto-fill
add three more. Wrap a new integration in `AuditOperation::run(...)` to expose it.
Sources include `warp-table.paste`, `warp-table.fill`, `warp-sheet.save`,
`warp-import.run`, `warp-import.undo`, `warp-shift.save`, `warp-shift.publish`,
`warp-shift.auto-fill`, and the other names in the integration table.
