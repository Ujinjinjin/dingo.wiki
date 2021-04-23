# Config controller

```bash
config:
  Group of commands to work with configs

Usage:
  dingo config [options] [command]

Options:
  -?, -h, --help    Show help and usage information

Commands:
  init      Initialize dingo configuration file
  show      Show current dingo configuration
  update    Update config file
```

## init

Action: Initialize dingo configuration file

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --config-path | -c | custom path to configuration file |

Usage:

```bash
 dingo config init [options]
```

## show

Action: Show current dingo configuration

Usage:

```bash
$ dingo config show [options]

No compatible config file found. Showing default configs

connection string: Server=;Port=;Database=;User Id=;Password=;
    provider name: PostgreSQL.9.5
 migration schema: public
  migration table: dingo_migration
   search pattern: *.sql
```

## update

Action: Update config file

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --config-path | -c | custom path to configuration file |
| --provider-name | - | database provider name |
| --migration-schema | - | database schema for you migrations |
| --migration-table | - | database table, where all migrations are stored |
| --search-pattern | - | pattern to search migration files in specified directory |

Usage:

```bash
dingo config update [options]
```
