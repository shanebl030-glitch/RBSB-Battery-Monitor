# RBSB Battery Monitor — Changelog

Created and Designed by Shane BlackbuRn — New Zealand.

## v1.1.1 — Custom Voice Alerts

- Distinct bundled low-battery and critical-battery voice recordings.
- Play immediately and repeat every 60 seconds while the warning remains active.
- Stop on dismissal, reminder deferral, charger connection, suspension or application exit.
- Critical voice warning replaces the low-battery recording without overlapping.
- Per-stream volume via paplay (pulseaudio-utils); existing explicit sound preferences retained.
- 64 automated non-GUI tests passed; live audio and physical suspension not verified in the build environment.

## v1.1.0 — Custom Battery Warning & Protection

- Dedicated low and critical battery warning windows, independent of widget transparency.
- Configurable low, critical and automatic suspension thresholds; countdown, reminders and extension.
- Opt-in real system suspension using systemd-logind, with charger and authorisation checks.
- Safe simulation and separate explicitly confirmed real suspension test.
- Local warning, charger and sleep/resume events.
- Linux's existing battery protection remains unchanged.

## v1.0.1 — Widget Transparency

- Adjustable 0–100% widget transparency, live preview and saved preference.
- System tray and command-line recovery for a fully transparent widget.
- Original battery drawing and dashboard appearance retained.

## v1.0.0 — Initial public release

- Desktop battery widget, battery health, protection monitoring, device monitoring, power analysis, local historical graphs and reports.
- Native Debian installer, proprietary freeware licence and optional NZ$1.47 PayPal support link.
