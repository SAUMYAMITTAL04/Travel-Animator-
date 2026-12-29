

# 🌍 2026 Travel Timeline Animator

Turn your Google Maps Timeline into a cinematic **28-second vertical (9:16) satellite travel video** — rendered 100% locally in your browser with zero server uploads.

![Privacy](https://img.shields.io/badge/Privacy-100%25%20Local-brightgreen?style=for-the-badge)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-blue?style=for-the-badge)
![Resolution](https://img.shields.io/badge/Export-1080x1920%20MP4%2FWebM-purple?style=for-the-badge)

### 🚀 [Try the Live App](https://saumyamittal04.github.io/Travel-Animator-/)

---

## ✨ Features

* **100% Browser-Local & Private:** Your `Timeline.json` never leaves your device. Everything is parsed and rendered right inside your browser.
* **Automatic Home & Work Privacy Shield:** Automatically detects `HOME`, `INFERRED_HOME`, `WORK`, and `INFERRED_WORK` visits and masks all coordinates within an adjustable `0.5 km – 3.0 km` radius.
* **Free Satellite Map Engine:** Powered by Esri World Imagery with optional place/boundary labels and smooth parent-tile fallback scaling.
* **Cinematic 28-Second Animation:**
  * **0s – 23s:** Smooth camera tracking following a single continuous, pulsing glowing dot across multi-coloured neon routes (colour-coded by month or trip) with live dates, locations, and a running kilometre counter.
  * **23s – 28s:** Smooth zoom-out finale revealing your entire year of travel at once.
* **Native 9:16 Video Export:** Records directly from the `1080×1920` HTML5 Canvas using `MediaRecorder` to a downloadable `.mp4` or `.webm` file — ready for Instagram Reels, YouTube Shorts, or WhatsApp Status.
* **Built-In Demo Mode:** Pre-loaded with a sample 2026 India journey so anyone can test it instantly.

---

## 📱 How to Get Your `Timeline.json`

### On Android
1. Open **Settings** → **Location** → **Location Services** → **Timeline**.
2. Tap **Export Timeline data** and save `Timeline.json` to your device.

### On iOS
1. Open the **Google Maps** app and tap your profile picture.
2. Go to **Your Timeline** → tap the **`...`** menu → **Location & privacy settings**.
3. Tap **Export Timeline data** and save `Timeline.json`.

*(Supports both the newer on-device `semanticSegments` format and legacy Google Takeout `timelineObjects` / `locations` exports.)*

---

## 🛠️ Tech Stack

* **HTML5 Canvas & Vanilla JavaScript** — single self-contained file, no build step or frameworks required.
* **Web Mercator Projection** — custom tile-loading and camera interpolation engine.
* **Esri World Imagery** — free satellite basemap tiles.
* **MediaRecorder API** — client-side `1080×1920` video capture.

---

## 🔒 Privacy Guarantee

Location history is deeply personal. This project has **no backend, no analytics, and no tracking**. You can even load the page, switch on Airplane Mode to verify your JSON parses offline, and reconnect only to fetch satellite map tiles.

---

## 📄 License

MIT License — feel free to fork, customize, and share your own travel recaps!
