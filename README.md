# always-on-monitor

[Português (Brasil)](README.pt-BR.md)

**Your Linux PC boots without its monitor. You connect the monitor, and the screen stays black. This fixes it.**

![Before: black screen after switching the monitor back. After: the login screen is ready.](assets/before-after.gif)

It can happen when:

- **the HDMI switch is on another computer** while this one boots;
- **the cable is unplugged** and you connect it later;
- **the monitor is off** and you turn it on after the PC. This one depends on the monitor: many still identify themselves while off or in standby.

Without a monitor at boot, the login screen may never start properly, and you restart the PC just to log in. `always-on-monitor` saves your monitor's identity and tells Linux that it is always connected, so the login screen starts anyway.

- **One command to install, one to undo**
- **Nothing running in the background:** only configuration files, read at boot
- **No extra hardware:** no HDMI dummy plug needed

On the computer where this started, the login screen was ready 14 seconds after boot, with the monitor still on the other computer.

[Install it](#install) · [See what it changes](#what-it-changes)

## Requirements

- A Debian-based system (Linux Mint, Ubuntu, Debian) with GRUB and `initramfs-tools`
- For NVIDIA GPUs: the NVIDIA driver and an X11 session

## Tested on

The approach was tested on Linux Mint 22.3, kernel 7.0, X11, LightDM, an RTX 3060 Ti with NVIDIA driver 620.73.04, and one HDMI monitor shared through a switch. The monitor-off case was not tested. This script generalizes that manual setup; its full install has not been tested on other computers. AMD and Intel GPUs use only the kernel part and are untested.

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

## How it works

Every monitor sends the computer a small block of data called EDID, with its model and supported resolutions. This tool saves a copy of it and makes the kernel, and Xorg on NVIDIA, use that copy and treat the output as connected.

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
