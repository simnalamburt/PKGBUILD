PKGBUILD
========
Homemade Arch Linux packages for personal needs.

- [gitstatus-simnalamburt](gitstatus-simnalamburt) — Git status daemon with Bash and Zsh bindings

### Build from source
Review the package's `PKGBUILD`, then run [`makepkg`] from the directory
containing it to install dependencies, build the package, and install it.

```bash
makepkg -si
```

### Install prebuilt packages
To install my signed binaries, first trust my PGP public key.

```bash
sudo pacman-key -r 0F85F46EE242057F
sudo pacman-key --lsign-key 0F85F46EE242057F
```

&nbsp;

### Archives
These packages are outdated, but have been preserved for historical reasons.

- [libsndfile](archive/libsndfile)
- [nginx-mainline-mod-brotli](archive/nginx-mainline-mod-brotli)
- [nouveau-fw](archive/nouveau-fw)
- [npm](archive/npm)
- [sway-im](archive/sway-im)
- [yarn](archive/yarn)

&nbsp;

--------
*PKGBUILD* is primarily distributed under the terms of both the [MIT license]
and the [Apache License (Version 2.0)]. See [COPYRIGHT] for details.

[`makepkg`]: https://man.archlinux.org/man/makepkg.8.en
[MIT license]: LICENSE-MIT
[Apache License (Version 2.0)]: LICENSE-APACHE
[COPYRIGHT]: COPYRIGHT
