# Provider controller

```bash
provider:
  Group of commands to manage database provider

Usage:
  dingo provider [options] [command]

Options:
  -?, -h, --help    Show help and usage information

Commands:
  choose      Choose database provider from supported list
  list        Display list of supported database providers
  validate    Validate chosen database provider
```

## choose

Action: Choose database provider from supported list

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --config-path | -c | custom path to configuration file |

Usage:

```bash
dingo provider choose [options]
```

## list

Action:  Display list of supported database providers

Usage:

```bash
$ dingo provider list

1. PostgreSQL.9.5
2. SqlServer.2017
```

## validate

Action: Validate chosen database provider

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --config-path | -c | custom path to configuration file |

Usage:

```bash
dingo provider validate [options]
```
