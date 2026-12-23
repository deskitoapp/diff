# Deskito Diff: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

The Android app has no network permission: photos and comparisons never leave the device unless you share a report yourself.

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Diff<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **CAMERA** | To take the before and after photos. |
| **VIBRATE** | Haptic feedback while you approach the original viewpoint. |
| **POST_NOTIFICATIONS** | To notify changes detected in Guardian mode. |

You can check them on your phone in **Settings → Apps → Deskito Diff → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%LOCALAPPDATA%\DeskitoDiff`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device.

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
