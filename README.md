# Snagline releases

Installers for **Snagline**: report an issue once, get the ticket number back by email, and post it to Microsoft Teams automatically.

## Download

Open the [latest release](https://github.com/Muhammad-Usman-911/Snagline-Release/releases/latest) and pick:

| You use | Download |
|---|---|
| Windows 10 / 11 | `Snagline-Setup-X.Y.Z.exe` |
| Linux | `Snagline-X.Y.Z-x86_64.AppImage` (make it executable: `chmod +x`, then run) |
| Debian / Ubuntu (manual updates) | `Snagline-X.Y.Z-amd64.deb` |

Windows shows "Windows protected your PC" because the installer isn't code-signed: click **More info → Run anyway**.

## Updates

Snagline updates itself from this page. It checks every few hours (or **Settings → Updates → Check now**), downloads the new
version in the background and shows **Restart to update**. The `.deb` version is updated by installing the new `.deb`.

This repository only holds the release files. The `latest.yml` / `latest-linux.yml` files on each release are what the app
reads to find updates; don't delete them.
