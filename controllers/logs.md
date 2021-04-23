# Logs controller

```bash
logs:
  Group of command to work with logs

Usage:
  dingo logs [options] [command]

Options:
  -?, -h, --help    Show help and usage information

Commands:
  level    Switch level of logging
  prune    Prune dingo log files
```

## level

Action: Switch level of logging

Options:
| name | synonym | description |
|-----:|:-------:|:------------|
| --config-path | -c | custom path to configuration file |
| --log-level | -l | integer representation of logging level |

Usage:

```bash
 dingo logs level [options]
```

or

```bash
$ dingo logs level -c "path/to/config"

? Please, choose desired level of logging:
  Trace (0)
  Debug (1)
  Information (2)
  Warning (3)
  Error (4)
> Critical (5)
  None (6)
```

## prune

Action: Prune dingo log files

Usage:

```bash
dingo logs prune
```

## logs location

dingo stores its log file in `/usr/share/dingo/logs`
