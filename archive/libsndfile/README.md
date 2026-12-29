> **OUTDATED**: See https://archlinux.org/packages/extra/x86_64/libsndfile/ for the latest package.

&nbsp;

libsndfile
========
The [libsndfile](https://libsndfile.github.io/libsndfile/) package for Arch Linux.

To install the prebuilt package, run the following commands.

```bash
# Trust the signing key once
sudo pacman-key -r 13E12F01AD9C017AA999A7FE0F85F46EE242057F
sudo pacman-key --lsign-key 13E12F01AD9C017AA999A7FE0F85F46EE242057F

sudo pacman -U https://i.hyeon.me/PKGBUILD/libsndfile-1.0.31-1-x86_64.pkg.tar.zst
```

Alternatively, run this command in the package directory to build from source.

```bash
makepkg -si
```
