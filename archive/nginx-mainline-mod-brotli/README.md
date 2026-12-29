> **OUTDATED**: See https://aur.archlinux.org/packages/nginx-mainline-mod-brotli/ for the latest package.

&nbsp;

nginx-mainline-mod-brotli
========
The [ngx_brotli](https://github.com/google/ngx_brotli) package for Arch Linux.

To install the prebuilt package, run the following commands.

```bash
# Trust the signing key once
sudo pacman-key -r 13E12F01AD9C017AA999A7FE0F85F46EE242057F
sudo pacman-key --lsign-key 13E12F01AD9C017AA999A7FE0F85F46EE242057F

sudo pacman -U https://i.hyeon.me/PKGBUILD/nginx-mainline-mod-brotli-1.13.2-1-x86_64.pkg.tar.xz
```

Alternatively, run this command in the package directory to build from source.

```bash
makepkg -si
```
