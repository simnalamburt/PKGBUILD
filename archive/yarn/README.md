> **OUTDATED**: See https://archlinux.org/packages/community/any/yarn/ for the latest package.

&nbsp;

yarn
========
The [yarn](https://yarnpkg.com) package for Arch Linux.

To install the prebuilt package, run the following commands.

```bash
# Trust the signing key once
sudo pacman-key -r 13E12F01AD9C017AA999A7FE0F85F46EE242057F
sudo pacman-key --lsign-key 13E12F01AD9C017AA999A7FE0F85F46EE242057F

sudo pacman -U https://i.hyeon.me/PKGBUILD/yarn-0.27.5-1-any.pkg.tar.xz
```

Alternatively, run this command in the package directory to build from source.

```bash
makepkg -si
```
