# Time Since Fire

An Ecoscope workflow that maps **how long ago each part of an area last burned**: for every 500 m patch of ground, the years from its most recent burn to the end of a period you choose.

It uses NASA's MODIS burned-area satellite record, which runs from November 2000 to about two months ago. For each area you get a map in the dashboard and a GeoTIFF you can download for QGIS or ArcGIS.

Use it to see where fire is recent, where fuel has been building up for years, and which places have not burned at all in the record.

**Contents:** [Reading the map](#reading-the-map) · [Running it](#running-it) · [The GeoTIFF](#the-geotiff) · [What MODIS can and can't see](#what-modis-can-and-cant-see) · [Common questions](#common-questions)

---

## Reading the map

Each area has its own map, titled **Time Since Fire**. Pick the area with the **Area** filter at the top of the dashboard.

The map is made of 500 m squares called *pixels*. Each pixel is coloured by **how many years before the end of the period it last burned**:

| Legend | The pixel last burned… |
|---|---|
| **< 1** | less than 1 year before |
| **1–2** | 1 to 2 years before |
| **2–5** | 2 to 5 years before |
| **5–10** | 5 to 10 years before |
| **10–15** | 10 to 15 years before |
| **15–20** | 15 to 20 years before |
| **20+** | 20 years or more before |
| **No fire since …** (light grey) | not at all in the period |

### An example

Take one pixel and a period that ends in September 2026. MODIS saw it burn in 2019, in 2021 and in March 2024.

Only the most recent burn counts: March 2024. From March 2024 to the end of September 2026 is about 2.5 years, so the pixel is coloured **2–5**.

A pixel next to it that never burned in the whole period has no last burn to count from. It is shown as **No fire since Nov 2000** (the start of the period).

### Things to know

- **Years are counted back from the date in the legend title,** for example *Years since fire, to Sep 2026*. That is your Until date, or the newest MODIS month if Until is later.
- **Only the most recent burn counts.** A pixel that burned every year until 2020 and one that burned only once, in 2020, get the same colour. To see how often places burn, use [Fire Frequency](https://github.com/wildlife-dynamics/fire-frequency).
- **"No fire since" has no number.** Its time since fire is longer than the record, so it gets its own colour, light grey by default.
- **Colours mean the same on every map.** The classes are fixed, so you can compare areas and runs side by side.
- **Short periods show fewer classes.** In a period of 2010 – 2015 nothing can have last burned 10 or more years before the end, so the legend stops at 5–10, and unburned pixels read *No fire since Jan 2010*.

---

## Running it

Open the workflow in Ecoscope and fill in the form from top to bottom. Only the Earth Engine connection, the time range and the region need you; everything else has a default.

1. **Set Workflow Details:** a name for the run, such as `Mara time since fire 2026`.
2. **Connect to Earth Engine:** your Google Earth Engine connection. The analysis runs there.
3. **Time Range:**
   - **Until** is the date years are counted back from. Set it to today to ask "how long ago did each place last burn?" Dates past the newest MODIS month are moved back to it, and the legend shows the date used.
   - **Since** is how far back to look for a burn. It defaults to 1 November 2000, the start of the MODIS record. Pixels with no burn after Since are shown as "No fire since" that date.
4. **Load Region of Interest:** the areas to map. Each area gets its own map. Choose one source:
   - a **file**: a GeoPackage (`.gpkg`) or GeoParquet (`.parquet`) with a `name` column;
   - a **URL** to such a file;
   - an **EarthRanger** site and one of its **Spatial Feature Groups**.

   The area names appear in the Area filter and in the GeoTIFF file names.
5. **Fire Analysis:** leave **Burned Area Dataset** as `MODIS/061/MCD64A1`. **GeoTIFF Pixel Size** (*Advanced*) sets the GeoTIFF's resolution in metres; the default, 500, is MODIS's own.
6. **Map Style:**
   - **Palette:** the colours from the most recent fires (first) to the oldest (last). The default is the original Fire Monitoring notebook's red → yellow → green → blue, and you can edit, add or reorder colours (2 to 7). Presets are also available: Spectral, Red → yellow → blue, Brown → orange → yellow and Inferno.
   - **Not Burned Colour:** how "No fire since" pixels look: **Light grey** (default, see-through) or **Transparent** (uncoloured and left out of the legend).
   - **Fire Layer Opacity** (*Advanced*, default 0.9): lower it to see more of the base map.
7. **Base Maps** (*Advanced*): satellite imagery by default.
8. Press **Run**.

---

## The GeoTIFF

Each area's GeoTIFF is in the dashboard's **Files** tab, which lists the file for the area chosen in the Area filter. It is named after the area, for example `years_since_fire_Mara_Serengeti.tif`.

It holds the exact value for every pixel, not the legend classes:

| Value | Means |
|---|---|
| `0` or more | years since the last burn, with decimals: `2.5` is two and a half years |
| `-1` | no burn in the period ("No fire since") |
| no data | outside the area |

**Leave out `-1` before averaging.** It marks "no burn", it isn't a number of years, and averaging it in pulls the result down. In Python: `np.nanmean(np.where(a == -1, np.nan, a))`. In QGIS, add `-1` as a no-data value. Report the share of `-1` pixels on its own, for example "40% of the area hasn't burned since Nov 2000".

The file is in latitude/longitude (EPSG:4326) and clipped to the area. The meaning of its values is also in the band description, which QGIS and ArcGIS show in the layer properties.

---

## What MODIS can and can't see

The workflow uses **MODIS MCD64A1**, NASA's monthly global burned-area product.

- **Pixels are 500 m.** Small fires, and fires that burn only part of a pixel, are often missed, so "No fire since" can be wrong where only small fires burned.
- **Some fires are hidden.** Low-intensity fires under trees, and burns covered by cloud for weeks, can be missed.
- **MODIS records the day of each burn,** so time since fire is measured in days and shown in years.
- **The record starts in November 2000** and runs one to two months behind today.

---

## Common questions

**Most of my area is light grey.**
MODIS saw no burn there since your Since date. This is normal in forest and dry areas with little grass. If you expected fires, they may have been small: MODIS misses many fires under a few hectares.

**The legend ends earlier than the date I set.**
Your Until date was past the newest MODIS data, so years are counted from the newest MODIS month.

**The map shows only the area's outline, with no satellite background.**
Wait a few seconds: the map draws once the background has loaded.

**Why does a place that burns every year look the same as one that burned once?**
Time since fire only looks at the most recent burn. For how often places burn, use [Fire Frequency](https://github.com/wildlife-dynamics/fire-frequency).

**One area's GeoTIFF replaced another's.**
File names keep only the letters and numbers of the area name and turn everything else into `_`. "Mara / Serengeti" and "Mara Serengeti" both become `Mara_Serengeti`. Give areas distinct names.

---

Based on the "Fire Monitoring" notebook by Han Olff (University of Groningen) and Jake Wall. MODIS data: Giglio, L., Justice, C., Boschetti, L., Roy, D. (2021). *MODIS/Terra+Aqua Burned Area Monthly L3 Global 500m SIN Grid V061.* NASA EOSDIS Land Processes DAAC.

For developers: how the workflow works inside, running it locally and releasing are in [DEVELOPMENT.md](DEVELOPMENT.md).
