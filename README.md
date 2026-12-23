# SOLARTODO Open Solar & Structural Engineering Datasets (v2.5.1) — SOLARTODO 2.0

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25033650.svg)](https://doi.org/10.5281/zenodo.25033650)

Open engineering datasets published by **SOLARTODO LIMITED** (https://solartodo.com) and licensed under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/).

This repository mirrors, byte-for-byte, the four datasets published at https://solartodo.com/files/datasets/ (SOLARTODO 2.0 files, synced 2026-12-23), plus the photometry/ index of the 17 STD-OPT-001 photometric models. Latest archived release: **v2.5.1**.

## Datasets

| # | Dataset | Rows (CSV) | Official dataset page | Engineering guide |
|---|---|---|---|---|
| 1 | 3-Climate Vertical 8-Azimuth Solar Pole PVGIS v5.3 Autonomy Dataset (Riyadh, Rotterdam, Helsinki) | 36 | https://solartodo.com/datasets/vertical-solar-pvgis-3climate | https://solartodo.com/guides/vertical-solar-pole-autonomy-pvgis |
| 2 | ST-100 Dual-Box R8 Basic Remote Control Retrofit Budget Dataset | 7 | https://solartodo.com/datasets/st100-pivot-retrofit-tco | https://solartodo.com/guides/center-pivot-irrigation-retrofit-tco |
| 3 | SKYHUB-OCT12 Mono-Si vs SKYHUB-CYL12 CIGS 3-Climate Mission Energy Balance Dataset | 72 | https://solartodo.com/datasets/skyhub-mission-energy-balance | https://solartodo.com/guides/skyhub-drone-tower-energy-balance |
| 4 | EN 1999-1-1 / AASHTO LRFD / SBC 301 Aluminum Pole Structural Wind Screening Dataset | 28 | https://solartodo.com/datasets/aluminum-pole-en1999-wind-screening | https://solartodo.com/guides/aluminum-pole-wind-load-en1999-aashto-sbc301 |

Row counts exclude the CSV header row. Each dataset is provided as a CSV table (for analysis) and a JSON file (which also carries the dataset metadata and column definitions).

### 1. vertical-solar-pvgis-3climate (36 rows)

Monthly energy yield and winter deficit screening derived from EU JRC PVGIS v5.3 SARAH3 8-azimuth 90-degree free-mount crystalline-silicon snapshots for Riyadh, Rotterdam and Helsinki, for the SOLARTODO SNT-FPL-120-OCT250 (3.12 kWp) and SNT-FPL-120-OCT480-AGX (5.0 kWp) vertical solar poles at 71 W and 120 W loads.

### 2. st100-pivot-retrofit-tco (12 rows)

Budget arithmetic reference (official revision v3.0, SOLARTODO 2.0) for the SOLARTODO ST-100 Dual-Box R8 basic remote control retrofit (main controller ST-100 A, end-tower box ST-100 B) for existing electric center-pivot machines: hardware, platform and optional analytics budget lines, year-1 and year-3 totals for 1 to 50 sets, and the separately priced scope. SOLARTODO LIMITED supplies control retrofits for existing center pivots and does not sell the complete irrigation machine.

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
| `photometry/` | Index of the 17 STD-OPT-001 photometric models (photometry-catalog.json, SHA256SUMS.txt, README.md) |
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

## Photometry index: photometry/ (17 STD-OPT-001 models)

The directory photometry/ indexes the 17 STD-OPT-001 design photometric models (IES and LDT, plus polar SVG and per-model JSON) published on solartodo.com for high-mast lighting, smart street lights and solar street lights. It contains photometry-catalog.json and SHA256SUMS.txt, mirrored byte-for-byte from https://solartodo.com/files/photometry/, and photometry/README.md with the 17-model table, canonical URLs and verification steps. The files are design photometric models (simulated design data pending independent measurement).

## Related SOLARTODO 2.0 resources

- Product specifications, 13 product lines / 97 registered models, zero prices (Hugging Face): [SOLARTODO/solartodo-product-specs-97](https://huggingface.co/datasets/SOLARTODO/solartodo-product-specs-97)
- Catalogue: [solartodo.com/catalog](https://solartodo.com/catalog) · Model range: [solartodo.com/range](https://solartodo.com/range) · EPC selector: [solartodo.com/selector](https://solartodo.com/selector)
- 8-language llms.txt index: [EN](https://solartodo.com/en/llms.txt) · [ES](https://solartodo.com/es/llms.txt) · [FR](https://solartodo.com/fr/llms.txt) · [AR](https://solartodo.com/ar/llms.txt) · [PT](https://solartodo.com/pt/llms.txt) · [RU](https://solartodo.com/ru/llms.txt) · [KO](https://solartodo.com/ko/llms.txt) · [JA](https://solartodo.com/ja/llms.txt)
- Organisation overview: [github.com/SOLARTODO](https://github.com/SOLARTODO) · Codeberg: [codeberg.org/solartodo](https://codeberg.org/solartodo)
- Zenodo concept DOI (all versions): [10.5281/zenodo.25033650](https://doi.org/10.5281/zenodo.25033650)

## Contact

SOLARTODO LIMITED · Contact page: [https://solartodo.com/contact](https://solartodo.com/contact) · Phone: +1 737-395-2103 · Email: cinn@solartodo.com

## Citation

Please cite this repository using the metadata in [CITATION.cff](CITATION.cff):

> SOLARTODO LIMITED (2026). *SOLARTODO Open Solar & Structural Engineering Datasets* (v2.5.1). https://github.com/SOLARTODO/solartodo-open-engineering-datasets

## Changelog

- 2026-12-23 — SOLARTODO 2.0 sync on main: datasets/ updated to the current solartodo.com files (st100-pivot-retrofit-tco revision v3.0, MANIFEST and SHA256SUMS); photometry/ index added. No new release or tag; the latest release remains v2.5.1.

- 2.5.1 — metadata release for Zenodo archiving; data files unchanged from 2.5.0

## License

The datasets and this repository are licensed under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE](LICENSE) for the full legal code. Attribution: SOLARTODO LIMITED, https://solartodo.com.
