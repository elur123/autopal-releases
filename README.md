<!-- Draft of the README for the public repo elur123/autopal-releases (tasks-11 T11.16).
     Published there with docs/release/screenshots/ as its screenshots/ folder (emulator, 2026-12-09:
     demo data in PHP, debug ribbon hidden through ext.flutter.debugAllowBanner, status bar demo mode). -->

# AutoPal

**Your vehicles, your projects and an AI mechanic, all on your phone.**

AutoPal keeps track of your cars and motorcycles (services, fuel, reminders,
documents), plans your project builds, and has an AI mechanic that runs on the
phone itself. It's free, it works offline, and everything stays on your phone:
no account, no ads, no tracking.

**Website:** https://elur123.github.io/autopal-site/

<p>
  <img src="screenshots/home.png" width="200" alt="Home: your vehicles, quick actions and what's coming up">
  <img src="screenshots/chat.png" width="200" alt="The AI mechanic's answer: likely causes, safe checks and how urgent it is">
  <img src="screenshots/stop.png" width="200" alt="A STOP RIDING banner shown before the answer to a brakes question">
  <img src="screenshots/warning-lights.png" width="200" alt="Warning lights picked by symbol (light theme)">
  <img src="screenshots/project.png" width="200" alt="A project build with tasks, parts and its budget">
  <img src="screenshots/vehicle-light.png" width="200" alt="A car's fuel log and fuel economy (light theme)">
</p>

## What it does

- **Vehicles:** cars and motorcycles, with photos, odometer history and installed mods.
- **Maintenance and fuel:** service visits with parts, costs and receipt photos; fill-ups and fuel economy.
- **Reminders:** by date or by distance, with notifications; the app estimates when a distance reminder will be due.
- **Documents:** OR/CR, insurance, driver's license and more, with expiry reminders.
- **Project builds:** add / fix / upgrade tasks with parts, a shopping list, a budget and before / after photos.
- **AI mechanic:** describe a problem or add a photo of a warning light, and get likely causes, safe checks and how urgent it is, with the guides it used as sources. Safety questions (brakes, overheating, smoke, fuel smells…) get a STOP banner first.
- **Guides and checks:** 104 offline guides, warning lights by symbol, step-by-step guided checks, and about 9,500 fault codes (OBD-II).
- **Backup and restore** of everything, photos included, with an optional password.

## Install

1. On your phone, open the [latest release](https://github.com/elur123/autopal-releases/releases/latest).
2. Download the APK:
   - **autopal-<version>-arm64.apk**: for almost every Android phone of the last years, and the only kind that can run the AI mechanic. Take this one.
   - **autopal-<version>.apk**: the same app for every kind of phone, including older 32-bit ones.
3. Open the file and allow your browser or file manager to install apps when Android asks.

AutoPal needs **Android 8.0 or newer**. Updating: install the new APK over the
old one; your data stays. **Back up first** (More → Backup & restore → Create
backup file) and keep the file off the phone.

**Check the file (optional):** each APK has a `.sha256` file next to it. On a
computer, `sha256sum -c autopal-<version>-arm64.apk.sha256` (Linux / macOS) or
`Get-FileHash autopal-<version>-arm64.apk` (Windows PowerShell) should match it.

### The AI mechanic

The AI runs on the phone, so it needs a strong one: **Android 11 or newer, a
64-bit ARM processor and about 8 GB of RAM.** The app checks this for you
(Mechanic → Ask Pal → Set up). Setting it up downloads the model once (about
2.8 GB, on Wi-Fi unless you allow mobile data) and needs about 4.8 GB of free
space; it uses about 3.8 GB once installed and can be deleted again. After that
it works offline. On an 8 GB phone the first words come after about 10–15
seconds and a full answer takes about 50 seconds. Stay in the chat while it
answers: it is much slower in the background.

On other phones everything except the AI chat works: guides, warning lights,
guided checks and fault codes don't need it.

The AI gives general guidance and can be wrong. For anything about safety,
check with a qualified mechanic.

## Privacy

AutoPal has no account, no servers, no analytics and no ads. Your data never
leaves the phone unless you share a backup or a log yourself. The internet is
used only to download the AI model, for the update check if you turn it on, and
for links you open. Read the [privacy policy](https://elur123.github.io/autopal-releases/privacy/).

## Help and feedback

Found a problem or have an idea? [Open an issue](https://github.com/elur123/autopal-releases/issues).
To include the app's log: More → Export app log (personal details are removed;
nothing is sent by itself).

What changed in each version: [Releases](https://github.com/elur123/autopal-releases/releases).

AutoPal is Android only and English only for now.
