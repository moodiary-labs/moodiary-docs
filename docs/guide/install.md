# Install and update

## Supported platforms

| Platform | Status | How to get it |
| --- | --- | --- |
| Android | Released | Download the APK from [GitHub Releases](https://github.com/ZhuJHua/moodiary/releases/latest) |
| iOS | Released | Download from the [App Store](https://apps.apple.com/app/id6740092321) |
| Windows / macOS / Linux | 🚧 In progress | Coming soon |

::: tip System requirements
Android needs **9.0 (API 28)** or later; iOS needs **16.0** or later.
:::

## Install the Android app

1. Open the [Releases](https://github.com/ZhuJHua/moodiary/releases) page;
2. Find the `apk` attachment under the latest release and download it;
3. If your system warns about installing an app from an "unknown source", allow the installation to continue.

The package targets `arm64-v8a` devices — that is, the vast majority of phones and tablets from recent years.

## Install the iOS app

Open [Moodiary on the App Store](https://apps.apple.com/app/id6740092321) and install it.

## Update

- **Android**: use **Settings → About → Check for updates**, or download the latest APK from GitHub Releases and install it over the existing app.
- **iOS**: update through the App Store. Automatic updates follow your App Store settings.

::: warning Before updating
Keep a [backup](./export-import#backup) before updating. You do not need to uninstall the app.
:::

### Upgrading from older versions

- **Android 2.7.3 and earlier**: legacy database (Isar) migration was removed in 2.10.0. If you are on **2.8.1 or later**, you can update directly. If you are still on **2.7.3 or earlier**, update to **2.9.2** first without uninstalling, open the app to finish migrating, and then update to 2.10.0. If you already installed 2.10.0 directly, the app opens a notice screen with your old data untouched: you can choose to continue without it, or export a 2.7.3-importable backup ZIP, **share and save a copy outside the app and verify it is accessible before uninstalling 2.10.0** (otherwise uninstalling removes the ZIP along with your old data), then install 2.7.3 to restore the ZIP, update to 2.9.2 without uninstalling to migrate, and finally update to 2.10.0.
- **Sync and LAN compatibility**: 2.10.0 upgrades cloud sync (v4), LAN transfer (v5), and local backups. LAN transfer with 2.9.2 or earlier stops working immediately once a device updates to 2.10.0. For cloud sync, once a 2.10.0 device syncs with your remote and upgrades it, 2.9.2 and earlier can no longer sync with that remote. Update all your devices to 2.10.0.

## Where your data lives

Entries and metadata are stored in a local SQLite database; media files are stored separately in the app's private directory. Uninstalling the app **deletes your local entries and media**, so:

- Before you switch phones or reinstall, first [export](./export-import) or [sync](./sync) your data;
- The app cannot read other apps' directories, and a system "clear storage" action will also wipe your diary.
