# Migration Guide from DataMapper

This guide describes how to migrate Lokka from a DataMapper (DM) base to an ActiveRecord (AR) base.

## Overview

Lokka previously used DataMapper as its ORM but has since migrated to ActiveRecord. To carry over data from an existing DM-based Lokka, follow these two steps:

1. **Dump** — Export the DM database to JSON in the old environment
2. **Import** — Import the JSON data in the new environment

## Migration Steps

### Step 1: Dump Data in the Old Environment

Run the following in the old Lokka environment (DM-based):

```bash
# For SQLite
rake db:dump_dm SOURCE=db/lokka.sqlite3

# For PostgreSQL
rake db:dump_dm SOURCE=postgres://user:pass@host/lokka_db

# For MySQL
rake db:dump_dm SOURCE=mysql://user:pass@host/lokka_db
```

This generates `db/dm_dump.json`. Copy this file to your new environment.

### Step 2: Update to the New Lokka Code

```bash
git checkout feature/activerecord-migration  # or the latest main
bundle install
```

### Step 3: Set Up the New Database

```bash
rake db:setup
```

### Step 4: Import Data

Place `db/dm_dump.json` in the `db/` directory, then run:

```bash
rake db:import_dm
```

## Supported Tables

| Table | Description |
|---|---|
| `sites` | Site settings |
| `users` | Users |
| `categories` | Categories |
| `entries` | Posts and pages |
| `comments` | Comments |
| `snippets` | Snippets |
| `tags` | Tags |
| `taggings` | Taggings (join table) |
| `field_names` | Custom field names |
| `fields` | Custom field values |
| `options` | Option settings |

### Skipped Columns

- `sites.mobile_theme` — Removed in the new schema

## Troubleshooting

### Duplicate Errors (RecordNotUnique)

Duplicate data during import is automatically skipped. The log will display `⚠ Duplicate in ...`. This may occur when imported data conflicts with seed data created by `db:setup`.

**Solution:** Reset the database before importing:

```bash
rake db:reset
rake db:import_dm
```

### Table Not Found

`⚠ Table 'xxx' not found in source` — The table doesn't exist in the old database. This is normal for tables added by plugins.

`⚠ Target table 'xxx' doesn't exist` — Migration hasn't been completed in the new database. Run `rake db:migrate` first.

### dm_dump.json Not Found

`db/dm_dump.json` is required when running `rake db:import_dm`. Generate it by running `rake db:dump_dm` in the old environment.

### PostgreSQL Sequence Drift

After import, PostgreSQL sequences are automatically reset. To do it manually:

```sql
SELECT setval(pg_get_serial_sequence('entries', 'id'), (SELECT MAX(id) FROM entries));
```
