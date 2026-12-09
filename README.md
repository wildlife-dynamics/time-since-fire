# Time Since Fire (TSF)

Ecoscope workflow: years since each 500 m pixel last burned, counted back from the end of the chosen period, per area, from MODIS monthly burned area ([MCD64A1](https://developers.google.com/earth-engine/datasets/catalog/MODIS_061_MCD64A1)) in Google Earth Engine.

Ported from the "Fire Monitoring" Colab notebook by Han Olff (University of Groningen) and Jake Wall.

## Compile and run

Needs [pixi](https://pixi.sh). Set `ECOSCOPE_SRC` to a local ecoscope checkout until the burned-area tasks are released.

```bash
ECOSCOPE_SRC=/path/to/ecoscope pixi run compile
```

Run with `param.yaml`, given an Earth Engine service-account key as an ecoscope named connection. Results go to `/tmp/time-since-fire/output`, or `$OUT`:

```bash
export ECOSCOPE_WORKFLOWS__CONNECTIONS__EARTHENGINE__ECOSCOPE_POC__PRIVATE_KEY_FILE=/path/to/key.json
ECOSCOPE_SRC=/path/to/ecoscope ./dev/run.sh
```

## Outputs

One set per area:

| File | What |
|---|---|
| `*_map.html` | Map of years since fire in fixed classes (< 1, 1–2, 2–5, 5–10, 10–15, 15–20, 20+). Classes the period is too short to reach are left out of the legend. Areas with no fire in the period are light grey (or transparent, set in Map Style). |
| `years_since_fire_<area>.tif` | Years from the last burn to the end of the period. |
| `result.json` | Dashboard description. |

GeoTIFF values:

- `>= 0`: years since the last burn.
- `-1`: no fire in the period. The true time since fire is longer than the record, so it has no number. **Exclude -1 before averaging**, e.g. `np.nanmean(np.where(a == -1, np.nan, a))`.
- `NaN`: outside the area.

## Notes

- The period is clamped to the MODIS record: from Nov 2000 to the newest image's month (MODIS lags a month or two). Years since fire count from that month, and the legend says which it is ("Years since fire, to Sep 2026").
- MODIS 500 m misses many small or low-intensity fires, so "no fire since" can be wrong where only small fires burned.
- GeoTIFF names come from the area name with unsafe characters replaced, so two areas such as "Mara / Serengeti" and "Mara Serengeti" write the same file and the second overwrites the first.
