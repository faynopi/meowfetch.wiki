## Default configuration
config files are written in [toml](https://toml.io/). your configuration can be saved in `$XDG_CONFIG_HOME/meowfetch/meow.conf` or `$HOME/.meow.conf`. Because both of the mentioned paths require environment variables, there is also a fallback path:

| platform | fallback path    |
|----------|------------------|
| linux    | `/etc/meow.conf` |

## Configuration opetions
| Key | type/format | description | available options | default |
|-----|-------------|-------------|-------------------|---------|
| `core.widgets` | string of space separated values | meowfetch widgets | `cpu`, `mem`, `de`, `uptime`, `colors`, `os`, `shell` | `os cpu mem de colors` |
| `core.mode` | string | ASCII art color mode | `color` or `pride` | `color` |
| `core.color` | int | ASCII art color. this will be ignored if `core.mode` is set to `pride`. | range 0-255 | `5` |
| `core.border_style` | string | border style. | `round`, `single`, `double`, `none` | `round` |
| `core.border_mode` | string | border mode. `widgets` will only draw border around widgets. | `widgets`, `all` | `widgets` |
| `core.separator` | string | the information separator. | any string | `>` |
| `core.uppercase_name` | bool | uppercase name for widgets | `true` or `false` | `true` |
| `core.bold_name` | bool | bold name for widgets. | `true` or `false` | `true` |
| `core.bold_art` | bool | bold ASCII art. | `true` or `false` | `true` |
| `core.blockmode` | string | color block mode. | `circle`, `diamond`, `square` | `circle` |
| `opts.uptime_short` | bool | Short format of uptime. Short: `1H 2M 3S`. Long: `1 Hours 2 Mins 3 Secs` | `true` or `false` | `false` |
| `opts.memory_precent`| bool | Show memory precentage. | `true` or `false` | `false` |
| `opts.shell_path` | bool | Show shell path. if false basename will be shown. | `true` or `false` | `false` |
| `opts.shell_version` | bool | Show shell version. supported version at the time: bash, zsh, sh, yash, osh | `true` or `false` | `false` |

You can view the default configuration file [here](https://github.com/Itsnexn/meowfetch/blob/master/configs/meow.conf).