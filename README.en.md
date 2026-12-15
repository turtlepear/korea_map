# 🇰🇷 Korea Travel Map

[中文](README.md) | **English**

🌐 **Live site: https://turtlepear.github.io/korea_map/**

A free, no-sign-up travel map for visiting South Korea, built for Chinese-speaking (Taiwanese) travellers but usable by anyone. It works like Google Maps, adding what you need in Korea: Chinese/Korean/English search with automatic translation, transit, trip planning, ski resort piste maps, expense splitting, and shared lists with your travel buddies. It needs **no API keys and no backend of its own**. It installs to your phone's home screen like an app and works offline.

<p align="center">
  <img src="docs/demo.gif" width="240" alt="Typing “coffee” lists nearby cafés by distance">
  <img src="docs/screen-place.jpg" width="240" alt="Place details with Korean / Chinese / English names, weather and the nearest subway exit">
  <img src="docs/screen-group.jpg" width="240" alt="A shopping list shared with a travel group">
</p>
<p align="center">
  <img src="docs/screen-map.jpg" width="240" alt="Bilingual Chinese–Korean map labels in Myeongdong">
  <img src="docs/screen-nearby.jpg" width="240" alt="Nearby convenience stores with walking time">
  <img src="docs/screen-ski.jpg" width="240" alt="Ski piste map coloured by difficulty">
</p>

## Features

### 🔍 Search & map
- Search in Chinese, Korean or English with automatic translation, plus a hand-made alias table for well-known places (e.g. 南山塔 = N서울타워) so machine translation doesn't get them wrong
- Instant suggestions while typing from a local index of about 14,000 attractions, subway stations, favourites and ski resorts
- "Nearby" shortcuts (subway, convenience stores, restaurants, cafés, ATMs, pharmacies, toilets, fuel…) list results by distance with walking time in about a second; typing "GS25" or "nearby ATM" works too
- Map label languages: Chinese + Korean, Chinese, Korean, English, English + Korean, Korean + romanisation. Small shops and alleys that only have Korean names are translated on the fly
- Standard, bright, terrain and satellite maps; dark mode; offline map download

### 🧭 Getting around
- Walking, driving, cycling and public-transit routes with voice guidance
- Subway maps plus nearest stations and exits (Seoul, Busan, Daegu, Gwangju, Daejeon)
- Taxi fare estimates and a large-print Korean address to show the driver
- Airport transfer guide (Incheon T1/T2, Gimpo)

### 📅 Trip planning
- Day-by-day itineraries with automatic ordering, arrival times and opening-hours checks
- Hourly weather, "rain starts at…" alerts and indoor alternatives for rainy days
- Public holidays, air quality, and a departure countdown that tells you when to leave for the airport

### ⛷️ Skiing
- 14 ski resorts with transport and shuttle info
- Piste maps coloured by difficulty, plus lifts
- Summit and base weather (wind, frostbite, visibility, fresh snow)
- GPS ski log (runs, vertical drop, top speed), rental size guide, ski phrase cards

### 🗣️ Language
- Menu dictionary of common Korean dishes, flagging spicy, pork, beef and seafood
- Phrase cards to show or read aloud; conversation translation; photo translation (OCR)

### 💰 Money
- Expense tracker with group splitting, daily budget and exchange records
- Tax-refund calculator, shopping list, currency converter

### 👥 Group sharing
- Create a trip group and invite friends with a link or QR code, with no accounts needed
- Shopping list, checklist, expenses, itinerary, favourites and hotel can be viewed and edited together; each person chooses what to share
- Changes appear on everyone's phone within seconds, and lists show who changed each item
- Concurrent edits merge per item (last writer wins per item), and offline edits sync when you're back online
- **End-to-end encrypted** (AES-GCM) in the browser. The key lives only in the invite link's `#` fragment, so the storage server never sees your data. The emergency medical card is never shared.

### 🧳 Other
- Emergency medical card (Chinese/Korean, stored only on your phone), travel diary with photo import, GPS tracks, trip review
- Pre-trip checklist, size conversion, guide to useful Korean apps

## Install on your phone

- **iPhone (Safari):** open the site → Share → **Add to Home Screen**
- **Android (Chrome):** open the site → ⋮ → **Install app**

## How it works

Everything is a single static page (`index.html`) on GitHub Pages, with a Service Worker for offline use. There is no server code:

- Map data comes from OpenStreetMap, through OpenFreeMap vector tiles rendered with MapLibre GL inside Leaflet.
- Attraction, subway and ski data are pre-built weekly by GitHub Actions from the Overpass API into `data/*.json`.
- Group sharing stores encrypted per-member documents on a free key-value service and uses ntfy.sh only for "something changed" pings.

## Data sources

Maps © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors via [OpenFreeMap](https://openfreemap.org). Other sources:

| Purpose | Source |
|---|---|
| Search | Nominatim, [Photon](https://photon.komoot.io) |
| Routing | [FOSSGIS OSRM](https://routing.openstreetmap.de/about.html) |
| Public transit | [Transitous](https://transitous.org) |
| Weather | [Open-Meteo](https://open-meteo.com) |
| OCR | [tesseract.js](https://github.com/naptha/tesseract.js) |
| Group sharing | [textdb.online](https://textdb.online), [ntfy.sh](https://ntfy.sh) |

All of these are free public services with fair-use limits. The full table, with usage notes, is in the [Chinese README](README.md#資料來源與使用規定). All information is for reference only.

## License

MIT (see `LICENSE`). The bundled Leaflet (BSD-2), MapLibre GL JS (BSD-3), maplibre-gl-leaflet (ISC) and qrcode-generator (MIT) keep their own licenses.
