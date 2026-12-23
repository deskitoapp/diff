<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Diff icon"></p>

<h1 align="center">Deskito Diff</h1>

<p align="center"><strong>Before-and-after photo comparison that guides you back to the same viewpoint and highlights what changed.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/diff/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/diff?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/diff">Website</a>
</p>

<p align="center"><img src="assets/windows.png" width="860" alt="Deskito Diff running on Windows 11"></p>

Deskito Diff compares two photos of the same place and shows what is new, missing, moved or changed. On Android it guides you back to the original viewpoint with a ghost overlay, arrows and parking-sensor beeps, then shoots automatically. Alignment, lighting compensation and change detection run on the device: no account, no internet.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (installer or portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | None. Network permissions are removed from the Android app. |
| **Your data** | On the device. |
| **Languages** | English and Italian, plus the guides in six languages |
| **Price** | Free for personal and educational use |

## Who it's for

- Tenants and landlords documenting a rental at check-in and check-out
- Car rental customers and fleet managers checking for new damage
- Site managers, retailers and maintenance teams tracking progress or approved layouts
- Anyone monitoring cracks or changes over time

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/diff/releases/latest/download/DeskitoDiff-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/diff/releases/latest/download/DeskitoDiff-windows-x64-portable.zip) — unzip anywhere and run `Deskito Diff.exe`. |
| **winget** | `winget install Deskito.Diff` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoDiff) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/diff/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-1-home.png" width="190" alt="Deskito Diff on Android: 1 home">
<img src="assets/02-2-new-tour.png" width="190" alt="Deskito Diff on Android: 2 new tour">
<img src="assets/03-3-tour.png" width="190" alt="Deskito Diff on Android: 3 tour">
<img src="assets/04-4-result.png" width="190" alt="Deskito Diff on Android: 4 result">
</p>

<a id="features"></a>

## Features

### Back to the same viewpoint (Android)

- Ghost overlay of the old photo, outline mode, direction arrows and parking-sensor beeps.
- An auto-capture ring fires the shutter when the framing matches.

### Readable changes, not noisy pixels

- Perspective alignment and lighting compensation before comparing.
- Clear change boxes: New, Missing, Moved (with arrow), Changed.
- Review tools: swipe curtain, blink, synced zoom, a 1/N tour of the differences, ignore zones and an on-device people filter.

### Use cases

- Guided check-in and check-out tours for rentals and cars.
- Crack tracking in millimetres using a known reference, with a chart and an aligned timelapse.
- Then and now: line up a historical or shared photo with the same angle.
- Guardian mode: a still phone watches a room and saves any new change.

### Proof and reports

- Seal a check with a local integrity fingerprint, QR code and countersignature.
- Two-column PDF report or a local package file to share the tour.

## How your data moves

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Diff<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

The Android app has no network permission: photos and comparisons never leave the device unless you share a report yourself.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Change types** | New, Missing, Moved, Changed |
| **Processing** | On-device alignment and comparison (Rust engine) |
| **Export** | PDF report, tour package, timelapse |
| **Integrity** | Fingerprint, QR code, countersignature |

## On Windows

- Compare imported photos and tours, review the differences and export reports.
- Live viewpoint guidance and auto-capture need a phone camera and are available on Android.
- Data folder: `%LOCALAPPDATA%\DeskitoDiff`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [How to export a sealed Before/After PDF inspection report offline on site](docs/guides/en/export-sealed-before-after-pdf-inspection-report-offline.md)
- [How to line up and compare before/after photos from the exact same spot on Android](docs/guides/en/line-up-compare-before-after-photos-from-exact.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>Does Deskito Diff upload my photos?</b></summary>

No. The Android app has no network permission, needs no account and collects no telemetry. Comparisons run on the device.

</details>

<details><summary><b>Why do I need to stand in the same spot?</b></summary>

Photos taken from different angles create false differences. The ghost overlay, arrows and beeps bring you back to the original framing before shooting.

</details>

<details><summary><b>What kinds of change does it detect?</b></summary>

New objects, missing objects, moved objects (with an arrow) and changed areas, after correcting perspective and lighting.

</details>

<details><summary><b>Can I use it for a rental deposit?</b></summary>

Yes. Do a guided tour at check-in and repeat it at check-out: differences are highlighted room by room, and you can seal and export the result as PDF.

</details>

<details><summary><b>Can I measure a crack?</b></summary>

Yes, if a reference of known size is in the photo. The app measures in millimetres, charts changes over time and exports an aligned timelapse.

</details>

All 13 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Measurements of cracks depend on a known reference in the photo; they are an aid, not a certified survey.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Diff is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
