# Running Heatmap — Global

Turns a Strava data export into an interactive **world** heatmap. No API needed — just the zip file Strava lets you download.

Inspired by [moresamwilson/running-heatmap](https://github.com/moresamwilson/running-heatmap). This fork adds two things on top of the original:

- **Global map.** No date filter, no home detection, no radius clip — every outdoor activity in your export is rendered on one world map. Tracks are auto‑grouped into regional clusters (e.g. St Petersburg, Dubai, Tokyo become independent high‑resolution overlays on the same map).
- **Russian Strava export support.** Strava exports the activities CSV in your account language; this notebook accepts both English and Russian exports out of the box — column names, activity types and Russian date strings are normalised internally.

The output is a single self‑contained HTML file with six switchable raster layers plus an always‑visible *World overview tracks* vector layer that stays readable when zoomed out to continent / world scale:

| Layer | Colour | Shows |
|---|---|---|
| Frequency (linear) | Orange (Strava style) | How often you've run each path |
| Frequency (log) | Orange | Same, log scale — better when a few paths dominate |
| Pace (average) | Blue | Average pace — brighter = faster |
| Heart rate (average) | Red | Average HR — brighter = higher |
| Gradient (absolute) | White | Steepness — brighter = steeper |
| Gradient (change) | Green / purple | Direction — green = descending, purple = ascending |
| **World overview tracks** | Amber lines | Simplified vector tracks visible at world / continent zoom |

Colour scales (pace, HR, gradient) and the frequency normalisation are computed **globally** across all clusters, so the same colour means the same thing on every continent.

---

## Setup

```bash
pip install -r requirements.txt
```

Python 3.10+ is recommended.

## Usage

1. Request your data from Strava: **Settings → My Account → Download or Delete Your Account → Download Request**.
2. Unzip the export and place the folder next to `heatmap.ipynb`.
3. Update the config cell at the top of `heatmap.ipynb`:

   ```python
   ACTIVITIES_DIR  = "your_export_folder"             # name of the unzipped Strava export
   ACTIVITY_TYPES  = ["Run", "Ride", "Hike", "Walk"]  # English or Russian names both work
   ```

4. Run all cells. The map is saved to `outputs/heatmap.html`.

That's it. No dates, no home — every outdoor GPS activity in your export ends up on the map.

## Russian Strava exports

Strava produces the activities CSV in the language of your account. This notebook handles English and Russian exports interchangeably:

- **Column names.** English (`Activity Date`, `Activity Type`, `Activity Name`, `Distance`, `Filename`) and the Russian variants Strava actually uses (`Дата тренировки`, `Тип активности`, `Название тренировки`, `Расстояние` / `Дистанция`, `Название файла`, …) are normalised to a single internal schema in `normalize_strava_columns`.
- **Activity types.** Configure `ACTIVITY_TYPES` with English names (`["Run", "Ride", "Hike", "Walk"]`) — `normalize_activity_types` also accepts the Russian Strava names (`Бег`, `Пробежка`, `Беговая дорожка`, `Велосипед`, `Заезд`, `Велозаезд`, `Прогулка`, `Ходьба`, `Поход`, `Тренировка`, plus the `Virtual Run` / `Virtual Ride` variants).
- **Dates.** `parse_strava_date_ru` tolerates English ISO timestamps and Russian forms like `11 мая 2026 г., 15:12:02`, `29 апр. 2026 г., 06:11:37`, `21.09.2025 10:15`, etc.

If your export uses some other column name, add it to the `ru_to_en` dict in `normalize_strava_columns`.

## How global clustering works

A single Web‑Mercator raster at 3 m/px covering activities in several cities would be tens of gigabytes, so tracks are first grouped into **regional clusters** by centroid distance (`CLUSTER_THRESHOLD_KM`, default 50 km — keeps a city plus its suburbs together while splitting different cities apart). Every cluster is then rasterised independently in Web Mercator with an adaptive resolution capped at `MAX_GRID_DIMENSION` pixels per side; small clusters use full `MIN_METERS_PER_PIXEL` resolution, very wide ones step the pixel size up automatically.

The map opens fitted to the union bounding box of all clusters. Each raster layer is a single `FeatureGroup` containing one `ImageOverlay` per cluster, so toggling a layer in the legend shows / hides every cluster of that type at once.

## World overview layer

Raster pixels become invisible when you zoom out to continents, so a separate **World overview tracks** vector layer is added on top with simplified, brighter, thicker `PolyLine`s — visible at any zoom. Tune it in the config cell:

```python
WORLD_OVERVIEW_SHOW = True
WORLD_OVERVIEW_WEIGHT = 3
WORLD_OVERVIEW_OPACITY = 0.85
WORLD_OVERVIEW_MAX_POINTS_PER_TRACK = 800   # per-track downsampling
```

## Caching

Parsing `.fit.gz` files is slow, so:

- GPS **start points** are cached in `<export>/_gps_cache.json` (used to drop indoor / no‑GPS activities by their GPS spread).
- Full **GPS tracks** (lat, lon, speed, HR, altitude) are cached in `cache/track_cache.json`.

Re‑running the notebook only parses `.fit.gz` files that aren't already in the cache. Delete a cache file if you need to force a re‑parse.

---

## Notes

### The frequency map measures time on path, not number of passes

GPS records at ~1 Hz, so the frequency layers count GPS samples per pixel rather than distinct activities. A slower run deposits more points on the same path than a faster one. In practice this means the map shows something closer to time spent on each road than how many times you've run it — which is arguably more useful, but worth knowing.

The log scale version exists because a few favourite routes tend to dominate completely on a linear scale, washing out everything else.

### Pace and HR are all‑time averages

Each pixel is the mean across every activity that ever crossed it. A route you used to run slowly but now run fast will show somewhere in the middle.

Because global mode mixes every activity type you allow (runs *and* rides *and* walks if you ask for all of them), the auto pace range can look extreme — for example a `Walk` at ~1 m/s and a fast `Ride` at ~7 m/s pull the percentiles apart. If that bothers you, set `SPEED_MIN_MS` / `SPEED_MAX_MS` manually in the config, or restrict `ACTIVITY_TYPES` to a single mode.

### The gradient layers are only as good as GPS altitude

GPS altitude is much noisier than horizontal position — typically ±10–20 m vertically versus ±3–5 m horizontally. The gradient layers are reliable on hilly terrain but can look noisy on flat routes where the signal‑to‑noise is poor.

### Why the code uses two different projections

The raster grid is built in Web Mercator (EPSG:3857) so it aligns directly to the basemap tiles without any reprojection. But Web Mercator distorts distances at higher latitudes, so anything involving real‑world metres — currently just the rise / run calculation for gradient — uses a local UTM projection instead. A new UTM zone is picked per cluster from its centroid. The visual output is unaffected, it just means the underlying measurements are accurate.

## Licence

MIT, same as the [original project](https://github.com/moresamwilson/running-heatmap).
