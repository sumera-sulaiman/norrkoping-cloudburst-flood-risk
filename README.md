# Cloudburst flood risk near public facilities in Norrköping

Which schools, preschools, care homes and clinics in Norrköping could see water around them during a heavy cloudburst? I screened 221 public facilities against a cloudburst flood map and the Motala ström river flood zones in QGIS.

![Cloudburst flood risk map of Norrköping](images/norrkoping_flood_risk_map.png)

## Key findings

- **221 public facilities screened.** 98 preschools, 86 schools, 27 social facilities (such as care homes), 9 clinics and 1 hospital.
- **About half (108) have 10 cm or more of water within 25 m** in a 100-year cloudburst, adjusted for an end-of-century climate.
- **About 30% (66) have 30 cm or more**, and 21 have 50 cm or more.
- **None of the facilities sit inside the 100-year river flood zone.** Two schools (Real Gymnasiet and Kunskapsgymnasiet) are within about 10–13 m of its edge.
- **For these facilities, the bigger risk is cloudburst water, not the river.** Cloudburst flooding is spread across the whole city, not just along the river.

## What I did

1. **Facilities.** Downloaded schools, preschools, social facilities, clinics and hospitals in Norrköping from OpenStreetMap, merged them into one layer and removed 8 duplicates (the same facility mapped twice), leaving 221.
2. **Projection.** Worked in SWEREF 99 TM (EPSG:3006), Sweden's national grid, so distances are in metres.
3. **Buffer.** Drew a 25 m zone around each facility to capture the ground around the building.
4. **Zonal statistics.** Took the maximum cloudburst water depth inside each 25 m zone from the 100-year cloudburst raster.
5. **River flood zones.** Fixed the geometries of the Motala ström flood zones (100-year, 200-year and the highest calculated flow) and checked which facilities fall inside them.
6. **Map.** Classed facilities by depth (under 10 cm, 10–30 cm, 30–50 cm, 50 cm or more) and designed the final map layout.

## Files

| File | What it is |
|---|---|
| `images/norrkoping_flood_risk_map.png` | The final map |
| `data/facilities_cloudburst_depth.csv` | Results table, one row per facility with its maximum water depth and depth class |
| `data/facilities_cloudburst_depth.geojson` | The same results as a map layer. Click it on GitHub to see an interactive map. |
| `qgis/Norrkoping_flood_risk.qgz` | My QGIS project file |

The QGIS project points to the original flood data on my computer, which isn't included here, so some layers will show as missing until you add the source data.

## Data sources

- **Flood data:** MSB, now MCF (the Swedish Civil Defence and Resilience Agency). The 100-year cloudburst map for Norrköping and the flood maps for Motala ström.
- **Facilities:** © OpenStreetMap contributors, available under the Open Database License (ODbL).
- **Basemap:** © OpenStreetMap contributors

## Limitations

- OpenStreetMap may be missing some facilities or show them at slightly different positions
- "Within 25 m" means water near the facility, not necessarily inside the building
- The cloudburst map is a model of one scenario. It doesn't include drainage capacity or local flood protection.
- This is a screening exercise to show where to look more closely, not a full risk assessment

## Tools

QGIS (buffers, zonal statistics, geometry fixing, print layout) · OpenStreetMap

---

*A self-directed learning project by Sumera Sulaiman S, MSc Science for Sustainable Development, Linköping University.*
