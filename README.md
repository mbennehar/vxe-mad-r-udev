# vxe-mad-r-udev

udev rule allowing non-root access to the **VXE MAD R 8K Dongle** (`Compx MAD 8K DONGLE`, `373b:1040`) so it can be configured via WebHID in Chromium-based browsers (Chrome, Brave, Edge, Vivaldi, etc.).

The rule uses the `70-` prefix so it runs before `/usr/lib/udev/rules.d/73-seat-late.rules`, ensuring systemd properly applies the `uaccess` ACL to the `/dev/hidraw*` nodes.

## Installation

### Arch / CachyOS (`makepkg`)

```sh
git clone https://github.com/mbennehar/vxe-mad-r-udev.git
cd vxe-mad-r-udev
makepkg -si
```

### Manual (any Linux distro)

```sh
sudo curl -o /etc/udev/rules.d/70-vxe-mad-r.rules https://raw.githubusercontent.com/mbennehar/vxe-mad-r-udev/main/70-vxe-mad-r.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=hidraw
```

Refresh the web configurator (or unplug and replug the dongle) after installing.

## Verification

```sh
ls -l /dev/hidraw*
```

The dongle's `hidraw` devices should show a `+` ACL (e.g. `crw-rw----+`).

## AI Disclaimer

This repository (including the udev rule troubleshooting, `PKGBUILD`, install script, and documentation) was created with assistance from **Google Antigravity** (using **Gemini Helium**). All files were tested and verified locally with a VXE MAD R 8K Dongle.

## License

[WTFPL](LICENSE) — do what the fuck you want to.
