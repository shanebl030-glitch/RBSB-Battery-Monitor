# RBSB Battery Monitor

**Version 1.0.0 · Free proprietary software for Linux Mint and Ubuntu**

Created and Designed by Shane BlackbuRn — New Zealand.

A lightweight horizontal desktop battery widget with a professional battery and power monitoring dashboard.

## Features

- Live battery percentage, charging status, runtime and health.
- Automatic login startup, saved position, position lock and optional always-on-top.
- Battery protection monitoring, including BIOS charging limits (read-only).
- CPU, GPU, memory and power analysis where supported.
- Bluetooth peripherals and compatible UPS monitoring.
- 90-day local history, graphs, notifications, CSV exports and reports.
- System tray integration and local diagnostics.

## Screenshots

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

*Screenshots use example readings for illustration. Select an image to view it at full size.*

## Download and install

The native Debian installer is intended for the [Releases page](https://github.com/shanebl030-glitch/RBSB-Battery-Monitor/releases). If no release is listed yet, the installer has not been published.

Close any older running widget before installing. In a terminal, from the folder containing the downloaded installer:

```bash
sudo apt install ./rbsb-battery-monitor_1.0.0_all.deb
rbsb-battery-monitor
```

Verify the download against [SHA256SUMS](SHA256SUMS):

```bash
sha256sum -c SHA256SUMS
```

Right-click the widget to open Battery Information & Status or change startup, position and size preferences.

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

The v1.0.0 build report records 30 passing non-GUI tests using mocked GTK imports and isolated Debian package checks with dependency checks bypassed. Live GTK, hardware, login startup, long-term stability and PayPal checkout require desktop verification. Hardware readings depend on operating-system and driver support.

## Licence

Proprietary — All Rights Reserved. Free for personal and commercial use. Modification and redistribution require prior written approval except where permitted by law or applicable third-party licences. See [Licence](LICENSE.txt), [Copyright](COPYRIGHT.txt) and [Third-party notices](THIRD-PARTY-NOTICES.txt).

Copyright © 2026 Shane BlackbuRn.
