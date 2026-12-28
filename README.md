# always-on-monitor

Fixes the black screen you get when a Linux computer boots without its monitor and you connect it later. This is common when two computers share one monitor through an HDMI switch.

It saves the identification data of your monitor (EDID: model and supported resolutions) and makes Linux treat that monitor as connected from boot. The login screen is then ready when you switch back.

## Requirements

- A Debian-based system (Linux Mint, Ubuntu, Debian) with GRUB and `initramfs-tools`
- For NVIDIA GPUs: the NVIDIA driver and an X11 session

## Tested on

The approach was tested on Linux Mint 22.3, kernel 7.0, X11, LightDM, an RTX 3060 Ti with NVIDIA driver 620.73.04, and one HDMI monitor. This script generalizes that manual setup; its full install has not been tested on other computers. AMD and Intel GPUs use only the kernel part and are untested.

## Install

With the monitor connected and showing this computer:

```bash
git clone https://github.com/Salv4d/always-on-monitor.git
cd always-on-monitor
sudo ./always-on-monitor install
```

Then reboot. With several monitors connected, choose one:

```bash
sudo ./always-on-monitor install --connector HDMI-A-1 --x-output HDMI-0
```

`ls /sys/class/drm` lists the connector names and `xrandr` lists the X output names.

## Undo

```bash
sudo ./always-on-monitor remove
```

Then reboot. If the screen stays black, press `Ctrl+Alt+F3`, log in and run the same command there.

Run `remove` before you change the monitor or the port: the saved data is valid only for that monitor on that port.

## What it changes

| File | Purpose |
| --- | --- |
| `/usr/lib/firmware/edid/always-on-monitor.bin` | Saved EDID |
| `/etc/default/grub.d/99-always-on-monitor.cfg` | Tells the kernel that the output is connected |
| `/etc/initramfs-tools/hooks/always-on-monitor` | Makes the EDID available early in boot |
| `/etc/X11/xorg.conf.d/99-always-on-monitor.conf` | Tells Xorg the same (NVIDIA only) |

It also runs `update-grub` and `update-initramfs -u`. An EDID can contain the serial number of your monitor, so do not publish that file.

## License

MIT
