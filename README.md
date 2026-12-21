# Sources, data and licences

All dataset pages were checked on 12 December 2026. The numerical snapshot in this project is fixed to reference year 2024.

## Data sources

1. **Eurostat - Tourism statistics (2024)** - the source article's interactive chart tables supply the 2024 tourism-intensity values for the EU aggregate and 27 Member States, and the 2024 foreign guest-night counts/shares for nine individually named destinations plus `Rest of EU`. [Article and source tables](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Tourism_statistics).
2. **Eurostat `tour_occ_ninat`** - annual nights spent at tourist accommodation establishments. [Data Browser](https://ec.europa.eu/eurostat/databrowser/view/tour_occ_ninat/default/table?lang=en).
3. **Eurostat `demo_pjan`** - population on 1 January by age and sex. It is an input used by Eurostat for the tourism-intensity indicator. [Data Browser](https://ec.europa.eu/eurostat/databrowser/view/demo_pjan/default/table?lang=en).
4. **Eurostat `tour_occ_nim`** - monthly nights spent at tourist accommodation establishments; also listed in the sources cited for the official comparative figure. [Data Browser](https://ec.europa.eu/eurostat/databrowser/view/tour_occ_nim/default/table?lang=en).

## Quality documentation

- [Occupancy of tourist accommodation establishments (tour_occ) - Eurostat ESMS metadata](https://ec.europa.eu/eurostat/cache/metadata/en/tour_occ_esms.htm).
- [Population and demography - methodology](https://ec.europa.eu/eurostat/en/web/population-demography/demography-population-stock-balance/methodology).
- [Population on 1 January - dataset description (tps00001)](https://ec.europa.eu/eurostat/databrowser/view/tps00001/default/table?lang=en).

## Licensing / reuse

[Eurostat copyright notice and free re-use of data](https://ec.europa.eu/eurostat/help/copyright-notice). The notice authorises reuse of statistical data, metadata, publications and dissemination tools for commercial and non-commercial purposes provided the source is acknowledged, subject to any dataset-specific conditions. Editorial content is described separately as CC BY 4.0. Do not treat the whole database as CC BY-SA or assume there are no dataset-specific notices.

## Data scope and limitations

- Tourism intensity is annual accommodation nights divided by the resident population; it is not the number of unique tourists or day visitors.
- The indicator covers nights in rented tourist accommodation. It excludes same-day visits, stays in second homes, staying with friends/relatives and smaller establishments outside the covered scope, as explained by Eurostat.
- The `foreign guest nights` table reports the nine countries named individually in the figure and a `Rest of EU` residual. It is not a full 27-country table of foreign-night counts.
- The project uses the published intensity values rather than independently recalculating the ratio from a fresh bulk extraction of the underlying multi-dimensional data. The underlying data codes are documented above.
