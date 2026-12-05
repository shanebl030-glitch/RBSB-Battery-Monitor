# Notifications & Battery Protection — v1.1.1

Right-click the widget and select **Notifications & Battery Protection**, or open the dashboard sidebar.

| Setting | Default for new installations |
|---|---|
| Custom warnings | Enabled |
| Low battery | 20% |
| Critical battery | 5% |
| Automatic suspension threshold | 5% |
| Automatic suspension | Off until explicitly enabled and confirmed |
| Countdown | 60 seconds |
| Countdown extension | 60 seconds |
| Reminder interval | 5 minutes |
| Voice alert repetition | Every 60 seconds while active |
| Voice volume | 70% |

Saved preferences are retained on upgrade. The critical threshold must be below the low threshold; the suspend threshold must be at or below the critical threshold.

## Voice warnings

The bundled recordings play through paplay (pulseaudio-utils), using PulseAudio or compatible PipeWire audio. They repeat every 60 seconds while a warning remains active. Critical audio supersedes low audio. Connecting a charger, dismissing, deferring a reminder, suspending or quitting stops playback. Cancelling suspension leaves the critical warning active, so its sound continues. The reminder interval is independent of the audio repeat interval.

## Real suspension and safe tests

Automatic suspension is opt-in. The countdown checks authorisation with systemd-logind, rechecks the charger and battery state, and requests Suspend(false) when eligible. No root escalation, forced suspend, inhibitor bypass or changes to the OS protection settings are made. Unknown charger state prevents automatic suspension. Linux may deny the request or act before the app countdown expires.

**Save your work before testing actual suspension.** Suspension cannot guarantee against data loss if the battery runs out during sleep.

Test low battery and Test critical battery are safe simulations; neither can request real suspension. The separate Test REAL system suspend option actually requests suspension after explicit confirmation, even on AC power.

## Reliability and limitations

UPower change signals are used where available, with one-second polling as fallback. Warning windows are independent of widget opacity. Window stacking and placement depend on the desktop window manager. X11 warnings target the pointer's monitor work area. Brief fades respect GTK animation preferences; urgent power transitions close immediately. Warnings, charger transitions and sleep/resume events are recorded in local history and diagnostics. If the app is quit, its warnings no longer operate. Operating system protection remains enabled.

## Validation

64 automated non-GUI tests passed using mocked GTK, logind and audio playback. Actual desktop rendering, audio output, physical suspension, charger transitions and multi-monitor positioning require live desktop validation.
