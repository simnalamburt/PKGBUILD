# uniqs

[uniqs](https://github.com/simnalamburt/uniqs) is a **streaming alternative
to `uniq(1)`**. It prints each distinct line the first time it appears,
without sorting or waiting for the input stream to end.

To install the prebuilt package, run the following commands.

```bash
# Trust the signing key once
sudo pacman-key -r 13E12F01AD9C017AA999A7FE0F85F46EE242057F
sudo pacman-key --lsign-key 13E12F01AD9C017AA999A7FE0F85F46EE242057F

sudo pacman -U 'https://i.hyeon.me/PKGBUILD/uniqs-0.1.3-1-x86_64.pkg.tar.zst'
```

Alternatively, run this command in the package directory to build from source.

```bash
makepkg -si
```

## Example

Show each distinct log message as it first appears, even while the log grows.

```bash
tail -f app.log | uniqs
```

```console
$ printf 'pear\napple\npear\n' | uniqs
pear
apple
```
