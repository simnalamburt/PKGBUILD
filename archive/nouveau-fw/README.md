> **ARCHIVED**: This package is no longer maintained.

nouveau-fw
========
Required firmwares to use hardware video acceleration with Nouveau.

To install the prebuilt package, run the following commands.

```bash
# Trust the signing key once
sudo pacman-key -r 13E12F01AD9C017AA999A7FE0F85F46EE242057F
sudo pacman-key --lsign-key 13E12F01AD9C017AA999A7FE0F85F46EE242057F

sudo pacman -U https://i.hyeon.me/PKGBUILD/nouveau-fw-340.108-1-any.pkg.tar.zst
```

Alternatively, run this command in the package directory to build from source.

```bash
makepkg -si
```

#### References
- https://nouveau.freedesktop.org/VideoAcceleration.html#firmware
- https://wiki.archlinux.org/index.php/Hardware_video_acceleration#NVIDIA
