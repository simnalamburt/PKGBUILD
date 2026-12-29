# gitstatus-simnalamburt

This package provides [my fork of gitstatus](https://github.com/simnalamburt/gitstatus)
and conflicts with the AUR `gitstatus` package.

To install the prebuilt package, run the following commands.

```bash
# Trust the signing key once
sudo pacman-key -r 13E12F01AD9C017AA999A7FE0F85F46EE242057F
sudo pacman-key --lsign-key 13E12F01AD9C017AA999A7FE0F85F46EE242057F

sudo pacman -U 'https://i.hyeon.me/PKGBUILD/gitstatus-simnalamburt-1.5.5%2Bsimnalamburt.18.g2124204-1-x86_64.pkg.tar.zst'
```

Alternatively, run this command in the package directory to build from source.

```bash
makepkg -si
```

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
