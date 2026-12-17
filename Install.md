Full details: [README, Install](https://github.com/Hazzatur/Dosis#download)

# Install

Every file is on the [latest release](https://github.com/Hazzatur/Dosis/releases/latest) page. This wiki has no
download links or certificate fingerprints on purpose: take both from the release page and the README only.

| You have | Get | Guide |
|---|---|---|
| Android 8.0 or newer | `dosis-<version>-foss.apk` | this page |
| Linux (x86_64) | `Dosis-<version>-x86_64.AppImage` | [docs/desktop.md](https://github.com/Hazzatur/Dosis/blob/main/docs/desktop.md) |
| Your own web server | `dosis-web-<version>.tar.gz` | [docs/web.md](https://github.com/Hazzatur/Dosis/blob/main/docs/web.md) |
| A sync server (optional) | see its guide | [docs/sync-server.md](https://github.com/Hazzatur/Dosis/blob/main/docs/sync-server.md) |

## Check the download

Check the file against `SHA256SUMS` from the same release, and the APK's signing certificate against the one in
the [README](https://github.com/Hazzatur/Dosis#download). The README has the commands.

## Android

1. Open the APK on your phone. When Android asks, allow installing apps from your browser or file manager.
2. The setup wizard opens. Go through every step: each one is something that can stop a reminder from ringing.
   On Xiaomi, Redmi and POCO phones it also covers Autostart and the lock-screen and background pop-ups.
3. Run the 10-second test with the phone locked, and check that it rings.
4. Any time later, Settings → "Will reminders ring?" shows the same checks, with a fix for each.

Updating to a newer release keeps your data.

**Switching from another build of Dosis** (for example a debug or self-built one): export a backup, install this
release, run the setup wizard and the test alarm, restore the backup, then uninstall the old app before your next
dose. While both are installed, both ring.

A backup holds your data only: set the reminder style, sound and alarm volume again in the new app.

## Linux and web

- Linux: make the AppImage executable and run it ([desktop guide](https://github.com/Hazzatur/Dosis/blob/main/docs/desktop.md#install-and-run)). It reminds you only while the computer is on and you're logged in.
- Web: there is no public Dosis website. Host it yourself; it reminds you only while a Dosis tab is open.
