<div align="center">

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [中文](README.zh.md)

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=TOILET%20FINDER%20KR&fontSize=46&fontColor=00F5D4&desc=29%2C571%20public%20toilets%20%C2%B7%20by%20distance%20%C2%B7%20with%20directions&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="TOILET FINDER KR" width="100%" />

# 🚻 Toilet Finder Korea

**Find the nearest public toilet from where you are, with a map and a walking time.**

<a href="https://bigad2007.github.io/hwajangsil-jido/"><img src="https://img.shields.io/badge/Open_the_map-00F5D4?style=for-the-badge&logo=googlechrome&logoColor=000000" alt="Live demo" /></a>
<img src="https://img.shields.io/badge/HTML-9B5DE5?style=for-the-badge&logo=html5&logoColor=000000" alt="HTML" />
<img src="https://img.shields.io/badge/Leaflet_1.9.4-00F5D4?style=for-the-badge&logo=leaflet&logoColor=000000" alt="Leaflet" />
<img src="https://img.shields.io/badge/Data-29%2C571-9B5DE5?style=for-the-badge&labelColor=000000" alt="29,571 records" />

</div>

---

## ✨ Features

| Feature | Detail |
|---|---|
| 📍 Search from my location | Takes GPS coordinates, sorts by distance, keeps updating through `watchPosition` as you move |
| 🗺️ Zoom-aware rendering | Dots when zoomed out, toilet pictograms when zoomed in, so 30,000 records stay smooth |
| 🚨 Emergency mode | One button shows the closest toilet and jumps straight to directions |
| 🔍 Name and address search | Filters as you type, reflected on the map and in the list at once |
| 🏷️ Condition filters | 24-hour · accessible · baby care · CCTV · emergency bell · location verified |
| 🧭 Directions | OSRM routes for walking, cycling and driving, with distance, estimated time and turn-by-turn steps |
| ⚠️ Coordinate confidence | Entries whose public-data coordinates are unverified are marked orange with a warning |

---

## 🧠 How it works

A **single HTML page** with no server. Leaflet draws the map, `toilets_data.js` in the same folder holds 29,571 national records, and routes come from the public OSRM router.

```mermaid
flowchart TD
    A["index.html loads"] --> B["Initialise Leaflet<br/>OpenStreetMap tiles"]
    B --> C["Parse toilets_data.js<br/>29,571 records → allData"]
    C --> D{"Browser location permission"}
    D -->|"granted"| E["Store current coordinates<br/>start watchPosition"]
    D -->|"denied/failed"| F["Use default coordinates<br/>Seoul City Hall"]
    E --> G["Haversine distance for every record"]
    F --> G
    G --> H["Build the top 60 list within 5km"]
    H --> I["Apply filters and sorting, render panel"]
    G --> J["Map move/zoom event"]
    J --> K{"Zoom level"}
    K -->|"15+"| L["220 pictogram icons"]
    K -->|"13–14"| M["450 small icons"]
    K -->|"10–12"| N["600 dot markers (1 in 3)"]
    K -->|"below 10"| O["2,500 dot markers (1 in 6)"]
    L --> P["Click a marker"]
    M --> P
    N --> P
    O --> P
    P --> Q["Detail panel<br/>hours · type · phone · walking time"]
    Q --> R{"Choose directions"}
    R -->|"walk/cycle/drive"| S["Call the OSRM route API"]
    S --> T["Route line + step list + estimated time"]
```

### What the design cares about

1. **30,000 records are never drawn at once.** `renderByZoom()` picks only what is inside the current `map.getBounds()` and changes the count and marker type by zoom level — detailed when zoomed in, density only when zoomed out.
2. **The view does not jump as you move.** In `openDetail(id, silent)`, `silent=true` refreshes only the distance number and skips the panel animation and map pan.
3. **The data is compacted.** Long field names from the original public data are shortened to `{i, n, a, la, ln, h, d, b, c, e, t, v, k, tel}` to keep the file small.
4. **Walking and cycling times use standard speeds.** There is no live traffic, so the real route distance is divided by a standard speed (walking 4 km/h, cycling 15 km/h); only driving uses OSRM's own duration.

---

## 🗂️ Structure

```text
hwajangsil-jido/
├── index.html          # UI + map + search/filter/detail/routing logic
├── toilets_data.js     # 29,571 public toilet records (TOILET_DATA)
├── README.md           # this document
└── README_hwajangsil.md
```

---

## 🚀 Run

```bash
git clone https://github.com/bigad2007/hwajangsil-jido.git
cd hwajangsil-jido
python3 -m http.server 8080
# open http://localhost:8080
```

- No install, no build. One HTML file and one data file, that is all.
- Opening the file directly works too, but location permission and OSRM requests are only reliable over **https or localhost**.
- Already deployed: <https://bigad2007.github.io/hwajangsil-jido/>

---

## ⚠️ Caveats

- If you deny location permission, the map shows the area around Seoul City Hall.
- Public data has entries whose coordinates do not match the real location. Records without a `v` value therefore get an orange marker and a note that coordinate accuracy may be low.
- The public OSRM server is a demo service and can be slow or briefly unavailable.
- Map tiles are OpenStreetMap; the data source is the Ministry of the Interior and Safety. Both terms apply.

---

## 📄 License & disclaimer

- Copyright belongs to **Bigad**. Unauthorized copying, redistribution and commercial use are not permitted.
- Toilet information is processed public data and may differ from actual operation. Checking before you visit is recommended.

---

<div align="center">

### 🔗 Made by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b></sub>

</div>
