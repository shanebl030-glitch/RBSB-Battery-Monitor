# RBSB Battery Monitor

**Version 1.1.1 · Free proprietary software for Linux Mint and Ubuntu**

See [Releases](https://github.com/shanebl030-glitch/RBSB-Battery-Monitor/releases) for the latest published installer.

Created and Designed by Shane BlackbuRn — New Zealand.

A lightweight horizontal desktop battery widget with a professional battery and power monitoring dashboard.

## What's new in v1.1.1

- Custom low and critical battery voice warnings that repeat every 60 seconds while active.
- Dedicated warning windows, configurable thresholds, reminders and sound volume.
- Optional real automatic suspension with a configurable countdown, charger cancellation and systemd-logind authorisation checks.
- Safe warning simulation and a separate, confirmed real suspension test.
- Adjustable 0–100% desktop widget transparency with saved preferences and recovery controls.

See the [changelog](CHANGELOG.md) and [Notifications & Battery Protection guide](docs/WARNING-SYSTEM.md).

## Features

- Live battery percentage, charging status, runtime and health.
- Automatic login startup, saved position, position lock and optional always-on-top.
- Battery protection monitoring, including BIOS charging limits (read-only).
- CPU, GPU, memory and power analysis where supported.
- Bluetooth peripherals and compatible UPS monitoring.
- 90-day local history, graphs, notifications, CSV exports and reports.
- System tray integration and local diagnostics.

## Screenshots

### Custom Battery Warnings & Protection — v1.1.1

Dedicated warning windows with voice alerts, configurable reminders and optional automatic suspension.

| Low battery warning | Critical battery warning |
| :---: | :---: |
| [![Low battery warning](screenshots/warning-low-battery.png)](screenshots/warning-low-battery.png) | [![Critical battery warning and countdown](screenshots/warning-critical-battery.png)](screenshots/warning-critical-battery.png) |

### Notifications & Battery Protection settings

Configure thresholds, countdowns, voice alerts and volume, and safely test warning states.

| Warning and protection preferences | Warning test controls |
| :---: | :---: |
| [![Notification and protection settings](screenshots/notification-protection-settings.png)](screenshots/notification-protection-settings.png) | [![Notification and protection tests](screenshots/notification-protection-settings-tests.png)](screenshots/notification-protection-settings-tests.png) |

### Adjustable widget transparency

Adjust the desktop battery widget from 0% to 100% transparency without affecting warning windows or the dashboard.

[![Widget transparency controls](screenshots/widget-transparency.png)](screenshots/widget-transparency.png)

*The v1.1.1 images above show example battery readings and settings. Click any image to enlarge it.*

---

### Original v1.0.0 gallery

### Desktop battery widget

A compact horizontal battery with all essential readings inside the casing.

| Normal operation | Charging | Low battery |
| :---: | :---: | :---: |
| <img src="screenshots/widget-desktop.png" width="250" alt="Desktop battery widget"> | <img src="screenshots/widget-charging.png" width="250" alt="Charging battery widget"> | <img src="screenshots/widget-low-battery.png" width="250" alt="Low battery widget"> |

### Widget settings

Right-click the battery for quick access to the dashboard, position locking, automatic startup and appearance controls.

<img src="screenshots/widget-menu.png" width="440" alt="Widget right-click settings menu">

### Information & Status dashboard

| Battery overview | Battery protection |
| :---: | :---: |
| [![Overview](screenshots/dashboard-overview.png)](screenshots/dashboard-overview.png) | [![Protection](screenshots/dashboard-protection.png)](screenshots/dashboard-protection.png) |
| **Battery health** | **Historical graphs** |
| [![Health](screenshots/dashboard-health.png)](screenshots/dashboard-health.png) | [![History](screenshots/dashboard-history.png)](screenshots/dashboard-history.png) |
| **Connected devices** | **Performance reports** |
| [![Devices](screenshots/dashboard-devices.png)](screenshots/dashboard-devices.png) | [![Reports](screenshots/dashboard-reports.png)](screenshots/dashboard-reports.png) |
| **Notification settings** | **About and developer support** |
| [![Settings](screenshots/dashboard-settings.png)](screenshots/dashboard-settings.png) | [![About](screenshots/about-page.png)](screenshots/about-page.png) |

*The original gallery shows v1.0.0 with example readings. Select an image to view it at full size.*

## Download and install

Download the native Debian installer from the [Releases page](https://github.com/shanebl030-glitch/RBSB-Battery-Monitor/releases). If v1.1.1 is not listed yet, it has not been published; the earlier v1.0.0 release remains available.

Close any older running widget before installing. For v1.1.1, open a terminal in the folder containing the downloaded installer:

```bash
sudo apt install ./rbsb-battery-monitor_1.1.1_all.deb
rbsb-battery-monitor
```

Download the matching [v1.1.1 SHA256SUMS](checksums/v1.1.1/SHA256SUMS) file into the same folder before checking:

```bash
sha256sum -c SHA256SUMS
```

The [v1.0.0 checksum](SHA256SUMS) is retained separately for the original installer.

Right-click the widget to open Battery Information & Status, change startup, position, size or transparency, or select **Notifications & Battery Protection**.

### Battery warnings and real suspension

Defaults are 20% low battery, 5% critical battery, 5% suspension threshold, and a 60-second countdown. Automatic suspension is off until explicitly enabled. Voice alerts repeat every minute while their warning remains active. Existing preferences are preserved.

Save your work before testing real suspension. The low and critical simulation buttons never suspend the computer; the separate real-suspend test does. Linux's existing power protection remains enabled. See the [warning and protection guide](docs/WARNING-SYSTEM.md).

For a fully transparent widget, restore visibility with:

```bash
rbsb-battery-monitor --reset-transparency
```

## Bluetooth troubleshooting

Not all peripherals report battery levels. Open Devices > Bluetooth diagnostics. On compatible BlueZ/audio systems, enabling the D-Bus experimental setting may help. Back up /etc/bluetooth/main.conf before editing, set Experimental = true under [General], leave KernelExperimental unchanged, and restart Bluetooth with sudo systemctl restart bluetooth. This temporarily disconnects devices. Restore the backup or undo the setting if problems occur. The application never changes Bluetooth or BIOS settings itself.

## Upgrade and uninstall

Close the widget, install the newer package and relaunch. Settings and history are retained under ~/.config/rbsb-battery-monitor (or XDG_CONFIG_HOME). To remove, disable automatic startup, quit the widget, and run:

```bash
sudo apt remove rbsb-battery-monitor
```

User data is retained intentionally.

## Support the developer

If you enjoy this app, consider [buying me a coffee for NZ$1.47 via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=M4EDN77T6EEPJ&item_name=Coffee+for+RBSB+Battery+Monitor&amount=1.47&currency_code=NZD). Contributions are optional. All features remain free. No advertisements, subscriptions or telemetry. Payment takes place externally.

## Validation

The v1.1.1 release records 64 passing automated non-GUI tests, including warning scheduling, charger cancellation, suspension logic and voice alert repetition. GTK, logind and audio calls were mocked; the package checksum was verified. Physical suspension, actual audio playback, multi-monitor placement and other live desktop behaviours have not been independently validated in the build environment. Hardware readings depend on operating-system and driver support.

## Licence

Proprietary — All Rights Reserved. Free for personal and commercial use. Modification and redistribution require prior written approval except where permitted by law or applicable third-party licences. See [Licence](LICENSE.txt), [Copyright](COPYRIGHT.txt) and [Third-party notices](THIRD-PARTY-NOTICES.txt).

Copyright © 2026 Shane BlackbuRn.
