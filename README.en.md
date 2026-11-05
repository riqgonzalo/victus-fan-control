# Victus Fan Control

🇬🇧 English · [🇪🇸 Español](README.md)

**A gamer-style KDE Plasma 6 widget to control the fans and monitor temperatures on HP Victus / Omen laptops in Linux**, using the `hp-wmi` driver that already ships with the kernel. No module building, no DKMS.

![Widget screenshot](docs/captura.png)

> The widget's labels are in Spanish.

**🙏 Does it work on your laptop? [Tell us your model](https://github.com/riqgonzalo/victus-fan-control/issues/new?template=reporte.yml)** so others know which models are supported.

## Features

- **Live RPM gauges** for both fans, with animated rotors that spin at the real speed.
- **Temperatures** for CPU, NVIDIA GPU and SSD with colored bars (green, amber, red).
- **Fan mode:** `AUTO` (firmware decides) or `TURBO` (max, 100 %). If the firmware silently switches back to auto, the widget reapplies your choice.
- **Power profile:** Power Saver, Balanced or Performance, via `power-profiles-daemon` or `tuned-ppd` (the same service Plasma's battery applet uses).
- **Battery-friendly:** only reads the NVIDIA GPU temperature when the GPU is already awake, so it doesn't wake it from sleep.
- Lives in the **system tray** and also opens as a window from the app menu: *Control de Ventiladores Victus*.

## Requirements

- KDE Plasma 6
- An HP laptop whose `hp-wmi` driver exposes `/sys/devices/platform/hp-wmi/hwmon/hwmon*/fan1_input` and `pwm1_enable`
- Optional: `nvidia-smi` for the GPU temperature

Tested on an **HP Victus 15-fa0xxx (board 8A4F)** with Fedora Kinoite 44 and Plasma 6.7.

## Install

```bash
git clone https://github.com/riqgonzalo/victus-fan-control.git
cd victus-fan-control && ./install.sh
```

The installer:

1. installs the widget with `kpackagetool6`;
2. adds the launcher to the app menu;
3. installs a udev rule at `/etc/udev/rules.d/90-hp-victus-fan.rules` that lets your admin group (`wheel` or `sudo`) change the fan mode. This step asks for your password.

Don't want the udev rule? Use `./install.sh --no-root`: the widget shows the data, but the AUTO/TURBO buttons are disabled.

To add it to a panel: right-click the panel → **Add Widgets** → *Control de Ventiladores Victus*, or enable it in the system tray settings.

## Uninstall

```bash
./uninstall.sh
```

## About manual RPM control

On many models (e.g. the **Victus 15-fa0**), HP's firmware only accepts two modes: **automatic** (`pwm1_enable = 2`) and **maximum** (`pwm1_enable = 0`). It rejects manual mode (`1`), so you can't set an exact speed. Some newer Victus/Omen models are getting manual control support in recent kernels; this widget uses whatever the kernel driver exposes.

## License

[GPL-3.0-or-later](LICENSE)
