# gitstatus-simnalamburt

This package provides [simnalamburt's fork of gitstatus](https://github.com/simnalamburt/gitstatus)
and conflicts with the AUR `gitstatus` package.

Run `makepkg -si` in this directory to build and install it. The daemon is
available at `/usr/bin/gitstatusd`.

## Powerlevel10k (p10k)

To use this daemon with Powerlevel10k, add the following line to `~/.zshrc`
**before** loading Powerlevel10k or the plugin manager that loads it.

```zsh
export GITSTATUS_DAEMON=/usr/bin/gitstatusd
```

Start a new Zsh session for the change to take effect. Powerlevel10k already
includes the shell bindings, so you can skip the steps below.

## Standalone shell bindings

### Bash

```bash
source /usr/share/gitstatus/gitstatus.plugin.sh
gitstatus_start
```

### Zsh

```zsh
source /usr/share/gitstatus/gitstatus.plugin.zsh
gitstatus_start MY
```
