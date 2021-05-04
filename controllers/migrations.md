# Migrations controller

```bash
migrations:
  Group of command to work with migrations

Usage:
  dingo migrations [options] [command]

Options:
  -?, -h, --help    Show help and usage information

Commands:
  new          Create new migration file
  handshake    Perform handshake connection to database to validate connection string
  run          Run migrations
  status       Show migration status
```

## new

Action: Creates new migration file

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --name | -n | name of the migration file |
| --path | -p | path where migration file will be created |

Usage:

```bash
dingo migrations new [options]
```

## handshake

Action: Performs handshake connection to database

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --config-path | -c | custom path to configuration file |

Usage:

```bash
dingo migrations handshake [options]
```

## run

Action: Applies new or updated migrations

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --migrations-root-path | -m | root path to database migration files |
| --config-path | -c | custom path to configuration file |
| --silent | -s | show less info about migration status |
| --connection-string | - | database connection string |
| --provider-name | - | database provider name |
| --migration-schema | - | database schema for you migrations |
| --migration-table | - | database table, where all migrations are stored |

Usage:

```bash
dingo migrations run [options]
```

## status

Action: Shows required actions for migration files

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --migrations-root-path | -m | root path to database migration files |
| --config-path | -c | custom path to configuration file |
| --silent | -s | show less info about migration status |

Usage:

```bash
dingo migrations status [options]
```
