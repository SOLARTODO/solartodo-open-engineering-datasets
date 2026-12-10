# SOLARTODO Open Solar & Structural Engineering Datasets (v2.5.1)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25033650.svg)](https://doi.org/10.5281/zenodo.25033650)

Open engineering datasets published by **SOLARTODO LIMITED** (https://solartodo.com) and licensed under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/).

This repository mirrors, byte-for-byte, the four datasets published at https://solartodo.com/files/datasets/. Version **v2.5.1**.

## Datasets

| # | Dataset | Rows (CSV) | Official dataset page | Engineering guide |
|---|---|---|---|---|
| 1 | 3-Climate Vertical 8-Azimuth Solar Pole PVGIS v5.3 Autonomy Dataset (Riyadh, Rotterdam, Helsinki) | 36 | https://solartodo.com/datasets/vertical-solar-pvgis-3climate | https://solartodo.com/guides/vertical-solar-pole-autonomy-pvgis |
| 2 | ST-100 Center-Pivot Parallel Retrofit vs OEM Control Panel Replacement TCO Dataset | 12 | https://solartodo.com/datasets/st100-pivot-retrofit-tco | https://solartodo.com/guides/center-pivot-irrigation-retrofit-tco |
| 3 | SKYHUB-OCT12 Mono-Si vs SKYHUB-CYL12 CIGS 3-Climate Mission Energy Balance Dataset | 72 | https://solartodo.com/datasets/skyhub-mission-energy-balance | https://solartodo.com/guides/skyhub-drone-tower-energy-balance |
| 4 | EN 1999-1-1 / AASHTO LRFD / SBC 301 Aluminum Pole Structural Wind Screening Dataset | 28 | https://solartodo.com/datasets/aluminum-pole-en1999-wind-screening | https://solartodo.com/guides/aluminum-pole-wind-load-en1999-aashto-sbc301 |

Row counts exclude the CSV header row. Each dataset is provided as a CSV table (for analysis) and a JSON file (which also carries the dataset metadata and column definitions).

### 1. vertical-solar-pvgis-3climate (36 rows)

Monthly energy yield and winter deficit screening derived from EU JRC PVGIS v5.3 SARAH3 8-azimuth 90-degree free-mount crystalline-silicon snapshots for Riyadh, Rotterdam and Helsinki, for the SOLARTODO SNT-FPL-120-OCT250 (3.12 kWp) and SNT-FPL-120-OCT480-AGX (5.0 kWp) vertical solar poles at 71 W and 120 W loads.

### 2. st100-pivot-retrofit-tco (12 rows)

Five-year comparison of the SOLARTODO ST-100 parallel non-invasive retrofit with OEM control panel replacement for center-pivot irrigation: avoided capital expenditure, simple payback and outage comparison across fleets of 1 to 50 pivots, including low-use boundary cases.

### 3. skyhub-mission-energy-balance (72 rows)

Monthly PVGIS v5.3 energy balance comparing SOLARTODO SKYHUB-OCT12 (3.0 kWp mono-Si) and SKYHUB-CYL12 (2.5 kWp CIGS) across Riyadh, Rotterdam and Helsinki, evaluated against 4,965 Wh/day full mission, 5,254 Wh/day peak summer and 3,600 Wh/day Eco-EMS drone loads.

### 4. aluminum-pole-en1999-wind-screening (28 rows)

Deterministic wind-load screening (30 to 65 m/s) for EN AW-6082-T6 aluminum poles covering SOLARTODO SNT-FPL-120-OCT250, stiffened and unstiffened SKYHUB-OCT12, and SKYHUB-CYL12, with welded HAZ bending, Class 3 local buckling and serviceability deflection checks, referenced to EN 1999-1-1, EN 1991-1-4, AASHTO LRFD and SBC 301.

> **Engineering screening results are preliminary selection reference only; construction must follow project-issued construction drawings.**

## Files

| Path | Description |
|---|---|
| `datasets/SHA256SUMS.txt` | SHA-256 checksums of the 9 data files below (as published on solartodo.com) |
| `datasets/MANIFEST.json` | Dataset manifest: slugs, guide slugs, checksums, byte sizes, license |
| `datasets/vertical-solar-pvgis-3climate.csv` / `.json` | Dataset 1 |
| `datasets/st100-pivot-retrofit-tco.csv` / `.json` | Dataset 2 |
| `datasets/skyhub-mission-energy-balance.csv` / `.json` | Dataset 3 |
| `datasets/aluminum-pole-en1999-wind-screening.csv` / `.json` | Dataset 4 |
| `LICENSE` | CC-BY-4.0 legal code |
| `CITATION.cff` | Citation metadata (Citation File Format 1.2.0) |
| `.zenodo.json` | Zenodo deposit metadata |

## Integrity verification

The 10 files in `datasets/` are mirrored unchanged from https://solartodo.com/files/datasets/. To verify them:

```bash
cd datasets
sha256sum -c SHA256SUMS.txt
```

Expected output: every listed file reports `OK` (9/9).

The same checksums file is published at https://solartodo.com/files/datasets/SHA256SUMS.txt.

## Citation

Please cite this repository using the metadata in [CITATION.cff](CITATION.cff):

> SOLARTODO LIMITED (2026). *SOLARTODO Open Solar & Structural Engineering Datasets* (v2.5.1). https://github.com/SOLARTODO/solartodo-open-engineering-datasets

## Changelog

- 2.5.1 — metadata release for Zenodo archiving; data files unchanged from 2.5.0

## License

The datasets and this repository are licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the full legal code. Attribution: SOLARTODO LIMITED, https://solartodo.com.
