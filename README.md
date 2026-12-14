# nyc-syringe-disposal-deserts
# NYC Parks Syringe Collections and Disposal Deserts

**Visualization:** [View the interactive Datawrapper Community District map]](https://www.datawrapper.de/_/zjUqG/)

## Overview
This project investigates whether discarded syringes in New York City parks are concentrated in "disposal deserts" parks located more than 0.5 miles from an official syringe drop-off location—or whether high syringe counts persist even where city-listed drop-off sites exist nearby.

## Key Findings
- **Proximity on paper does not prevent park syringe litter:** Across **352 parks** matched to official city boundary polygons, **265 parks (75.3%)** have at least one verified DSNY syringe drop-off site within 0.5 miles (median distance: **0.22 miles**), yet those parks accounted for **96.4% (227,018 of 235,396)** of all matched ground-collected syringes.
- **Disposal deserts:** **87 parks (24.7%)** have zero syringe drop-off sites within 0.5 miles (median distance: **0.64 miles**) and accounted for **3.6% (8,378)** of matched ground-collected syringes.
- **On-site park kiosks:** Across all 10,060 raw collection logs citywide, **3,351 logs (33.3%)** occurred at sites flagged `kiosk_site = YES` and accounted for **45.6% (109,245 of 239,644)** of all ground-collected syringes—an average of 32.6 ground syringes per log, compared to 19.4 per log at non-kiosk sites (`130,399` across `6,709` logs).
- **Borough disparities:** The **Bronx (120,475)** and **Manhattan (111,874)** accounted for **98.7%** of all matched ground-collected syringes, while **Staten Island (62.5%)** and **Brooklyn (55.6%)** had the largest share of analyzed parks located more than 0.5 miles from a drop-off site.

| Borough | Parks Analyzed | Disposal Desert Parks (>0.5 mi) | % Parks in Desert | Ground Syringes Collected | Median Distance to Nearest Drop-Off (mi) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Bronx** | 145 | 33 | 22.8% | 120,475 | 0.26 |
| **Manhattan** | 152 | 25 | 16.5% | 111,874 | 0.27 |
| **Brooklyn** | 36 | 20 | 55.6% | 2,689 | 0.61 |
| **Queens** | 11 | 4 | 36.4% | 274 | 0.38 |
| **Staten Island** | 8 | 5 | 62.5% | 84 | 0.58 |

## Data Sources
All datasets were downloaded from **NYC Open Data** on December 7, 2026:
1. **Summary of Syringe Data in NYC Parks** (`t8xi-d5wb`) — NYC Department of Parks and Recreation. Tracks syringe collection logs across city parks (`10,060` rows).
2. **Pharmaceutical and Syringe Drop-Off Locations in NYC** (`edk2-vkjh`) — NYC Department of Sanitation (DSNY). Directory of safe medication and sharps drop-off locations.
3. **Parks Properties** (`enfh-gkve`) — NYC Department of Parks and Recreation. GeoJSON boundary polygons and Community District (`BoroCD`) identifiers for NYC parkland.

## Methodology
1. **Cleaning & Aggregation (`pandas`):** Standardized park property IDs (`gispropnum`), converted text-formatted syringe counts into integers, extracted borough names from park ID prefixes, and summed syringe totals per park.
2. **Drop-Off Filtering:** Filtered the DSNY directory (`site_type`) to keep only locations accepting syringes or sharps, removing pharmacies that only collect unused medications, and dropped rows lacking valid coordinates.
3. **Spatial Analysis (`geopandas`):** Dissolved multi-parcel park geometries by `gispropnum` so counts were not duplicated across parcels, reprojected both park polygons and drop-off points into **NY State Plane (`EPSG:2263`, measured in feet)**, calculated edge-of-park distances to the nearest drop-off site (`sjoin_nearest`), and counted drop-off sites within 0.25-mile (1,320 ft) and 0.5-mile (2,640 ft) buffers.
4. **District Aggregation:** Joined park-level totals to NYC Community Districts (`BoroCD`) to produce the choropleth heatmap in Datawrapper.

## Limitations & Reporting Caveats
- **Spatial match coverage:** Out of 239,644 ground-collected syringes across 10,060 raw records, **235,396 (98.2%)** matched to 352 official park boundary polygons in `Parks_Properties`. The remaining 4,248 syringes (1.8%) lacked valid matching `gispropnum` property IDs and were excluded from spatial distance calculations.
- **Unpopulated kiosk count fields:** Although the NYC Parks schema contains `kiosk_syringes` and `kiosk_type` fields, `kiosk_syringes` sums to `0` and `kiosk_type` is null across all 10,060 records, indicating that inside-kiosk deposits are not logged in this public dataset. However, the populated `kiosk_site` flag (`YES` vs. `NO`) confirms that 45.6% of all logged ground syringes were collected at parks equipped with kiosks.
- **Collection vs. prevalence:** NYC Parks data reflects syringes logged during staff and outreach sweeps rather than a complete census of all syringe litter citywide; boroughs and parks with more frequent sweeps show higher collection totals.
- **Institutional access barriers:** Many sites in DSNY's directory are hospitals and nursing homes required under New York State law to accept household sharps, which often have limited daytime hours and security checkpoints compared to 24/7 outdoor kiosks.

## Repository Structure
- `README.md` — Project overview, key findings, methodology, and data caveats.
- `data/` — Unaltered raw datasets downloaded from NYC Open Data.
- `notebooks/` — Annotated Jupyter Notebook (`syringe_disposal_desert_analysis.ipynb`) containing all cleaning, spatial joins, and summary code.
- `output/` — Final cleaned CSV files (`parks_syringe_disposal_analysis.csv`, `top15_disposal_desert_parks.csv`, `borough_disposal_desert_summary.csv`, and `datawrapper_district_heatmap.csv`).
