🌐 [Türkçe Oku](README.md)

# 📺 AKA Launcher
A simple and lightweight home screen app for Android/Google TV/BOX, built from scratch with AI assistance. Free, ad-free, independent.

## ✨ Features
- 🪶 **Lightweight:** Pure Java, no external libraries; no ads or tracking.
- ⚙️ **Easy setup:** Required permissions and settings are guided step by step; automatic permission repair is attempted via ADB.
- 🏠 **Default launcher:** Choose AKA or System; role + set-home-activity is tried, retried up to 3 times, and falls back to the system role picker if needed.
- 🎮 **HOME button:** Short press opens home, long press opens the Recent Apps panel.
- ▶️ **Continue Watching:** Continue cards from apps like YouTube and Prime Video; unwanted cards can be removed.
- 📦 **App management:** Remove from dock, reorder, app info, uninstall/disable; critical system apps are protected.
- 🗂️ **File Manager:** Internal storage and USB drives; opens images, PDFs, video/audio, APK installation, text and ZIP files. Copy / Cut / Paste to Folder / Cancel Operation / Rename / Delete / Share / New Folder and multi-select. Back: short press goes to parent folder, 500 ms press closes.
- 🧹 **Recent Apps:** View running apps and close them one by one or all at once.
- 🕒 **Home screen & widget:** Clock, date, weather, and prayer/adhan info; quick access from the widget to Wi-Fi, Bluetooth, Inputs, System, and Launcher settings.
- 🎨 **Appearance:** Modern / Standard theme; Standard / Windows layout; Banner or Square view (with/without labels); UI and Box Size can be adjusted separately (Very Large to Very Small); Wallpaper display: Off / Online Sources / Local Wallpaper.
- 🌤️ **Location-based info:** Weather and prayer times based on manually entered location (fallback source is tried on connection issues).
- 🔄 **Updates:** Automatic update check (Off/Daily/Weekly/Monthly) and manual “Check for updates now” from Settings > About.
- 🛡️ **Safety:** Reset affects only AKA Launcher settings; system launcher restore/recovery options are available. Suspended system launchers are also supported.

## 📌 Installation Note
- 🚫 Play Protect must be off.
- 🔧 USB debugging must be enabled.
- ✅ Select **Allow** on the TV USB authorization prompt; checking “Always allow from this computer” prevents repeated prompts.

## 📷 Screenshots

| | | |
|---|---|---|
| ![1](screenshots/en/1.png) | ![2](screenshots/en/2.png) | ![3](screenshots/en/3.png) |
| ![4](screenshots/en/4.png) | ![5](screenshots/en/5.png) | ![6](screenshots/en/6.png) |
| ![7](screenshots/en/7.png) | ![VirusTotal](screenshots/total.png) | |
## ⚖️ Copyright and Use
© 2026 AKA Launcher. All rights reserved.

This project and the published APK files belong to AKA Launcher. Unauthorized copying, modification, redistribution, or republishing of the source code, APK, images, or project content is not allowed. The software is provided “as is”; use is at the user's own risk.

## 📄 Third-Party Licenses / Attributions
The app is developed in pure Java and contains no external libraries. The following external sources/services are subject to their own licenses and terms:

- **Media artwork:** Fetched from URLs provided by the content source or the app.
- **Wallpaper:** Pexels (https://www.pexels.com/license/), Unsplash (https://unsplash.com/license), Pixabay (https://pixabay.com/service/license-summary/), Wikimedia Commons (https://commons.wikimedia.org/w/api.php, https://creativecommons.org/publicdomain/zero/1.0/)
- **Prayer times:** Aladhan (https://api.aladhan.com/v1/timings/, https://aladhan.com/credits-and-terms), UmmahAPI (https://ummahapi.com/api/prayer-times, https://ummahapi.com/about)
- **Weather:** Open-Meteo Weather (https://api.open-meteo.com/v1/forecast, https://open-meteo.com/, CC BY 4.0), MET Norway (https://api.met.no/weatherapi/locationforecast/2.0/compact, https://api.met.no/doc/License)
- **Location search:** Open-Meteo Geocoding (https://geocoding-api.open-meteo.com/v1/search, https://www.geonames.org/, CC BY 4.0), Nominatim / OpenStreetMap (https://nominatim.openstreetmap.org/search, https://www.openstreetmap.org/copyright, ODbL)
