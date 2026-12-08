# The Weighted Climate Dataset

[![Code license: MIT](https://img.shields.io/badge/code%20license-MIT-blue.svg)](LICENSE)
[![Data license: CC0](https://img.shields.io/badge/data%20license-CC0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
[![Paper DOI](https://img.shields.io/badge/paper%20DOI-10.1038%2Fs41597--024--03304--1-informational.svg)](https://doi.org/10.1038/s41597-024-03304-1)
[![Data DOI](https://img.shields.io/badge/data%20DOI-10.6084%2Fm9.figshare.c.6973998-informational.svg)](https://doi.org/10.6084/m9.figshare.c.6973998.v1)

**Version 1.0.0** · [Changelog](#version-history)

Free, ready-to-use climate data for every country and region in the world, weighted by where people live and where economic activity happens.

## In plain terms

Researchers who study how climate affects economies and societies need climate data summarized by country or region. A simple average treats empty deserts and dense cities the same, so most studies instead give more weight to places where people live, where night-time lights show economic activity, or where crops are grown. These weighting steps are rarely documented, which makes published results hard to reproduce and compare.

The Weighted Climate Dataset does this processing once, transparently, for everyone. It combines four major climate data sources, applies five weighting options, and publishes the results for the whole world, countries, regions, and districts, from 1900 to today. You can explore and download the data with no coding through our [web dashboard](https://weightedclimatedata.streamlit.app/), and every processing step is in this repository.

## Quick links

| What | Where |
| --- | --- |
| Interactive dashboard (explore, filter, download) | https://weightedclimatedata.streamlit.app/ |
| Bulk downloads of the latest full dataset | [Bulk downloads](#bulk-downloads) below |
| Archived dataset from the 2024 paper (Figshare, CC0) | https://doi.org/10.6084/m9.figshare.c.6973998.v1 |
| Data paper (*Scientific Data*, 2024, open access) | https://doi.org/10.1038/s41597-024-03304-1 |
| Follow-up paper and talk (NeurIPS 2024 workshop) | https://www.climatechange.ai/papers/neurips2024/34 |
| Code (this repository) | https://github.com/CoMoS-SA/climaterepo |

## How to cite

If you use the data, please cite the data paper:

> Gortan, M., Testa, L., Fagiolo, G., & Lamperti, F. (2024). A unified dataset for pre-processed climate indicators weighted by gridded economic activity. *Scientific Data*, 11, 533. https://doi.org/10.1038/s41597-024-03304-1

```bibtex
@article{gortan2024climate,
  title     = {A unified dataset for pre-processed climate indicators weighted by gridded economic activity},
  author    = {Gortan, Marco and Testa, Lorenzo and Fagiolo, Giorgio and Lamperti, Francesco},
  journal   = {Scientific Data},
  volume    = {11},
  number    = {533},
  year      = {2024},
  doi       = {10.1038/s41597-024-03304-1}
}
```

If you use the newer features (daily data, minimum and maximum temperature, wind gusts, thresholds), please also cite:

```bibtex
@inproceedings{gortan2024weighting,
  title     = {Climate Impact Assessment Requires Weighting: Introducing the Weighted Climate Dataset},
  author    = {Gortan, Marco and Testa, Lorenzo and Fagiolo, Giorgio and Lamperti, Francesco},
  booktitle = {NeurIPS 2024 Workshop on Tackling Climate Change with Machine Learning},
  year      = {2024},
  url       = {https://www.climatechange.ai/papers/neurips2024/34}
}
```

Please also cite the original climate and weighting sources you use (DOIs in the tables below).

## What's in the dataset

### Climate variables

| Variable | File code | Unit | Sources |
| --- | --- | --- | --- |
| Average temperature | `tmp` | °C | CRU TS, ERA5, UDel |
| Minimum temperature | `tmpmin` | °C | ERA5 |
| Maximum temperature | `tmpmax` | °C | ERA5 |
| Precipitation | `pre` | mm | CRU TS, ERA5, UDel |
| Maximum wind gust | `gust` | m/s | ERA5 |
| SPEI, 1-month scale (drought index) | `spei01` | unitless | CSIC |
| SPEI, 12-month scale | `spei12` | unitless | CSIC |
| SPEI, 36-month scale | `spei36` | unitless | CSIC |

SPEI is the Standardised Precipitation-Evapotranspiration Index: negative values mean drier than usual, positive values wetter than usual.

### Climate data sources

| Source | File code | Years covered | Reference |
| --- | --- | --- | --- |
| Climatic Research Unit, CRU TS | `cru` | 1901–2024 | [10.1038/s41597-020-0453-3](https://doi.org/10.1038/s41597-020-0453-3) |
| ECMWF ERA5 reanalysis | `era` | 1940–2025 | [10.1002/qj.3803](https://doi.org/10.1002/qj.3803) |
| University of Delaware (UDel) | `dela` | 1900–2017 | [psl.noaa.gov](https://psl.noaa.gov/data/gridded/data.UDel_AirT_Precip.html) |
| CSIC global SPEI database | `spei` | 1901–2024 | [10.1175/2009JCLI2909.1](https://doi.org/10.1175/2009JCLI2909.1) |

### Weighting options

| Weighting | File code | Base years | Source |
| --- | --- | --- | --- |
| None (simple area average) | `un` | none | none |
| Population density | `pop` | 2000, 2005, 2010, 2015 | GPWv4, NASA SEDAC ([10.1080/23754931.2015.1014272](https://doi.org/10.1080/23754931.2015.1014272)) |
| Night-time lights | `lights` | 2000, 2005, 2010, 2015 | Li et al. 2020 ([10.1038/s41597-020-0510-y](https://doi.org/10.1038/s41597-020-0510-y)) |
| Cropland | `cropland` | 2000, 2005, 2010, 2015 | HYDE 3.2 ([10.17026/dans-25g-gez3](https://doi.org/10.17026/dans-25g-gez3)) |
| Concurrent population count | `concurrent` | changes over time | HYDE 3.2 and GPW |

"Concurrent population" uses population at the start of each decade, so weights change over time instead of being fixed at a base year.

### Geographic levels

| Level | File code | Units |
| --- | --- | --- |
| Whole world | `gadm_world` | one series for the planet |
| Countries | `gadm0` | GADM level 0 |
| First-level regions (states, provinces) | `gadm1` | GADM level 1 |
| Second-level units (districts, counties) | `gadm2` | GADM level 2 |
| European countries | `nuts0` | Eurostat NUTS 0 |
| European regions | `nuts1`, `nuts2`, `nuts3` | Eurostat NUTS 1–3 |

Boundaries come from [GADM](https://gadm.org/) version 4.1 and [Eurostat NUTS](https://ec.europa.eu/eurostat/web/nuts). Lookup tables that match codes to place names are in [`poly/`](poly/) and on the dashboard's Documentation page.

### Time resolution and thresholds

Data come as yearly, monthly, or (for ERA5) daily series. For ERA5, you can also set a threshold: a percentile or absolute value of a unit's historical distribution. The dashboard then counts, for each month or year, the days above the threshold or the cumulative degrees or millimetres above it. This is useful for studying heatwaves and extreme rainfall.

Not every combination exists. For example, SPEI is monthly only, and daily ERA5 data use the 2015 base year or concurrent population. The dashboard shows only valid combinations.

## Getting the data

### Dashboard

The [dashboard](https://weightedclimatedata.streamlit.app/) lets you pick a variable, source, geographic level, weighting, base year, years, and threshold. You can preview the series and download them as CSV, JSON, or Parquet, in wide or long format. Each download comes with a small metadata text file recording your choices, their sources, and how to cite the data. The **Climate Tracker** page shows near-real-time ERA5 daily temperature, updated daily with a six-day lag, compared with the 1940–2025 record.

### Bulk downloads

Full, up-to-date files for each geographic level are in public folders. No sign-in is needed.

| Level | Folder |
| --- | --- |
| `gadm_world` | https://cmu.box.com/s/q566o1o4xjlin83jvgbupwv2tgbk73t4 |
| `gadm0` | https://cmu.box.com/s/qaej7c5swi73fr24fkodtieq9qymh7bz |
| `gadm1` | https://cmu.box.com/s/qjflsyu33qcl1r9xw5ki4jtcmv2z9gx6 |
| `gadm2` | https://cmu.box.com/s/1jlbcza7vrsm8r1x1sw80qo0k3q2io6b |
| `nuts0` | https://cmu.box.com/s/jgs8ib9ac372zoy7pgfokotoc2lbhwau |
| `nuts1` | https://cmu.box.com/s/gv2psi0ntn0tvd9huyhopo84zfsfttr4 |
| `nuts2` | https://cmu.box.com/s/njpa3noriiajwlyzsy4hni2nkp7am13z |
| `nuts3` | https://cmu.box.com/s/bjz591wg261pw3u1zn2nzknszdilgihd |

### Archived version (Figshare)

The version described in the 2024 *Scientific Data* paper is permanently archived on Figshare under a CC0 license: https://doi.org/10.6084/m9.figshare.c.6973998.v1. It contains 216 CSV files (GADM0 and GADM1; temperature, precipitation, and SPEI). Inside the zip file, folders are organised first by geographic level and then by climate variable. Use this version to reproduce results from the paper; use the dashboard or bulk downloads for the latest data.

## File naming

Files downloaded from the dashboard follow one pattern (bulk-download files use the same codes):

```
{level}_{source}_{variable}_{weighting}_{baseyear}_{frequency}.{extension}
```

All codes are listed in the tables above. Frequency is `yearly`, `monthly`, or `daily`. For `un` and `concurrent` weighting, which have no base year, the base-year field is empty.

Examples:

- `gadm0_cru_tmp_pop_2000_yearly.csv`: country-level average temperature from CRU TS, weighted by 2000 population density, yearly
- `gadm1_era_pre_lights_2015_daily.parquet`: regional precipitation from ERA5, weighted by 2015 night-time lights, daily
- `gadm0_spei_spei12_un__monthly.csv`: country-level 12-month SPEI from CSIC, unweighted, monthly

Each data file downloaded from the dashboard comes with `metadata_{same name}.txt`.

## Data structure

**Wide format** (default): one row per date, one column per geographic unit. The first column holds the date.

| (date) | AFG | AGO | ALB | ... |
| --- | --- | --- | --- | --- |
| 2000-01-01 | 12.41 | 21.87 | 12.03 | ... |

**Long format**: one row per date and unit, with columns `year` / `month` / `day` (depending on frequency), the geographic level (for example `gadm0`), and the variable code (for example `tmp`).

- Dates are written as `YYYY-MM-DD`.
- Column names are GADM or NUTS codes. Countries use GADM's three-letter codes (`GID_0`, based on ISO 3166-1 alpha-3, for example `ITA`); regions use GADM codes such as `ITA_1_1`.
- Values are in the units listed in the variable table.

The figures in this example are illustrative, not real values.

## Repository structure

```
climaterepo/
├── 🏠_Home.py                 Dashboard entry point (Streamlit)
├── pages/                     Dashboard pages
│   ├── 1_⚡️_Climate Tracker.py   Near-real-time ERA5 daily temperature
│   ├── 2_👀_Explore Data.py      Charts and maps
│   ├── 3_📈_Download Data.py     Custom downloads and bulk-download links
│   ├── 4_📚_Documentation.py     Citations, code lookups, aggregated weights, GDP data
│   └── 5_🫶_Contacts.py
├── aggregation/               Scripts that build the dataset from raw grids
│   ├── README.txt             Raw-data sources, folder layout, software versions
│   ├── AUXIL.R                Loads weighting grids and administrative boundaries
│   ├── CRU.R, ERA5.R, UDELA.R, SPEI.R   Monthly series for each source
│   ├── all.monthly.R          Runs AUXIL.R and all four monthly scripts in order
│   └── daily/                 ERA5 daily pipeline
│       ├── get_era5_hourly.py             Downloads hourly ERA5 data
│       ├── from_hourly_to_daily_tmp.py    Hourly → daily temperature
│       ├── from_hourly_to_daily_prec.py   Hourly → daily precipitation
│       └── era5.aggregate.R               Daily series for countries and regions
├── replica/                   Validation against published studies
│   ├── burkerepl.R            Reproduces the country-level inputs of Burke et al. (2015)
│   └── kotzrepl.R             Reproduces the regional inputs of Kotz et al. (2022)
├── poly/                      Boundaries, code lookup tables, aggregated weights, GDP data
├── fgx/                       Images used by the dashboard
├── requirements.txt           Python packages for the dashboard
└── LICENSE                    MIT license for the code
```

## Reproducing the dataset

1. **Get the raw data.** Download the climate grids (CRU TS 4.07, ERA5, UDel, CSIC SPEI), weighting grids (GPWv4, Li et al. night lights, HYDE 3.2), and GADM 4.1 boundaries. Exact files, versions, and links are listed in [`aggregation/README.txt`](aggregation/README.txt).
2. **Set up R.** Install R 4.2.1 and the packages listed under [Software and versions](#software-and-versions).
3. **Load weights and boundaries.** Run `aggregation/AUXIL.R`.
4. **Build the monthly series.** Run `CRU.R`, `ERA5.R`, `UDELA.R`, and `SPEI.R` (or `all.monthly.R`). Each script overlays the climate grid on the weighting grid and computes weighted averages for every administrative unit using `exactextractr`.
5. **Build the daily ERA5 series (optional).** With Python 3.9 and a [Copernicus CDS](https://cds.climate.copernicus.eu/) account, run `get_era5_hourly.py`, then the two `from_hourly_to_daily_*.py` scripts, then `era5.aggregate.R`.
6. **Check the results.** Run the scripts in `replica/` to compare the output with the climate inputs of Burke et al. (2015) and Kotz et al. (2022), as described in the data paper.

The original processing ran on a Windows 11 laptop (Intel Core i7-1165G7, 16 GB RAM); the hourly ERA5 download ran on a virtual machine.

## Running the dashboard locally

```bash
git clone https://github.com/CoMoS-SA/climaterepo.git
cd climaterepo
pip install -r requirements.txt
streamlit run "🏠_Home.py"
```

The dashboard reads processed data from the project's cloud storage, using credentials kept in `.streamlit/secrets.toml`, which is not part of this repository. To run it on your own data, point the file paths in `pages/` to your own storage, or [contact us](#contact).

## Software and versions

**Dashboard (Python):** streamlit 1.52.0, geopandas 0.12.2, altair 5.0.1, duckdb 1.5.4, plotly 5.15.0, pyogrio 0.5.1, gcsfs 2024.6.1, st-files-connection (see `requirements.txt`).

**Aggregation (R 4.2.1):** exactextractr 0.9.1, terra 1.6-7, raster 3.5-29, sf 1.0-8, sp 1.5-0, dplyr 1.1.3, arrow 13.0.0, lubridate 1.8.0, stringr 1.4.0, dataPreparation 1.1.1, rstudioapi 0.14.

**ERA5 daily pipeline (Python 3.9.11):** cdsapi 0.6.1, pandas 2.1.0, xarray 2024.2.0.

All software used is free and open source.

## Version history

| Version / date | Change |
| --- | --- |
| 1.0.0 (December 2026) | First tagged release; MIT license added; README rewritten |
| July 2026 | Climate Tracker extended to whole-world and GADM2 resolution |
| July 2026 | Climate Tracker launched: near-real-time ERA5 daily temperature |
| May 2026 | All ERA5 data updated through 2025 |
| December 2025 | CRU TS and CSIC updated through 2024; SPEI-1, SPEI-12, and SPEI-36 added |
| November 2025 | Daily, monthly, and yearly data at GADM2 resolution added (bulk downloads) |
| December 2024 | NeurIPS workshop paper: daily ERA5 data, minimum and maximum temperature, wind gusts, thresholds |
| May 2024 | Initial public release with the *Scientific Data* paper; data archived on Figshare |

## License

- **Code** in this repository: [MIT License](LICENSE).
- **Data** archived on Figshare: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- The dataset is derived from third-party climate and weighting sources. Please respect and cite their terms (references in the tables above).

## Authors and contributions

The project is run at the [Institute of Economics](https://www.santannapisa.it/en/istituto/economia) and [L'EMbeDS](https://www.santannapisa.it/en/department-excellence/embeds), Sant'Anna School of Advanced Studies (Pisa, Italy).

Contributions follow the [CRediT taxonomy](https://credit.niso.org/):

- **Marco Gortan**: Conceptualization, Data curation, Formal analysis, Investigation, Methodology, Software, Validation, Visualization, Writing
- **Lorenzo Testa**: Conceptualization, Data curation, Formal analysis, Investigation, Methodology, Software, Validation, Visualization, Writing
- **Giorgio Fagiolo**: Conceptualization, Funding acquisition, Investigation, Methodology, Project administration, Resources, Supervision, Validation, Writing
- **Francesco Lamperti**: Conceptualization, Funding acquisition, Investigation, Methodology, Project administration, Resources, Supervision, Validation, Writing

## Contact

Questions, bug reports, and requests are welcome. Please [open an issue](https://github.com/CoMoS-SA/climaterepo/issues) or use the dashboard's Contacts page.