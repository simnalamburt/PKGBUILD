> **OUTDATED**: See https://archlinux.org/packages/community/any/npm/ for the latest package.

&nbsp;

npm
========
The [npm](https://www.npmjs.com/) package for Arch Linux.

To install the prebuilt package, run the following commands.

```bash
# Trust the signing key once
sudo pacman-key -r 13E12F01AD9C017AA999A7FE0F85F46EE242057F
sudo pacman-key --lsign-key 13E12F01AD9C017AA999A7FE0F85F46EE242057F

sudo pacman -U https://i.hyeon.me/PKGBUILD/npm-5.1.0-1-any.pkg.tar.xz
```

Alternatively, run this command in the package directory to build from source.

```bash
makepkg -si
```

#### References
- [What is holding npm5 back in the repos? - /r/archlinux](https://www.reddit.com/r/archlinux/comments/6ijx48/what_is_holding_npm5_back_in_the_repos/djdvsd8/)
