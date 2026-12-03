# Who Feels the Heat? Supplementary Methods and Outputs

Supplementary material for *Who Feels the Heat? Heat, Housing and the Ability to Cool Down in Singapore*, submitted for BPLN0077 Urban Lab II: Spatial Analysis, UCL Bartlett School of Planning, 2026/27.



**Author:** Xavier Jude Ong



This repository documents the work behind the report: the data sources, the land surface temperature (LST) derivation, a validation check, the spread of subzone temperatures and the outputs from GeoDa and SPSS. The report reads on its own. This page is here for anyone who wants to check or repeat the analysis.



## Contents

1. Data sources
2. Workflow
3. Land surface temperature derivation
4. Validation against the official product
5. Distribution of subzone temperature
6. Spatial autocorrelation
7. Statistical tests
8. Software
9. References

\---

## 1\. Data sources

|Dataset|Provider|Date|Unit or resolution|Used for|
|-|-|-|-|-|
|Landsat 9 Collection 2 Level-1 (Bands 4, 5, 10 and QA\_PIXEL), path 125 row 59|U.S. Geological Survey|13 March 2024, 11:17 local time|30 m (Band 10 resampled from 100 m)|LST, NDVI and cloud mask|
|Landsat 9 Collection 2 Level-2 surface temperature (ST\_B10)|U.S. Geological Survey|13 March 2024|30 m|Validation only|
|Master Plan 2019 Subzone Boundary (No Sea)|Urban Redevelopment Authority, via data.gov.sg|2019|332 subzones|Unit of analysis|
|Master Plan 2019 Land Use|Urban Redevelopment Authority, via data.gov.sg|2019|Land parcels|Residential mask|
|Singapore residents by planning area/subzone, age group, sex and type of dwelling|Department of Statistics Singapore|June 2024|Subzone|Population by dwelling type and age|
|Report on the Household Expenditure Survey 2023|Department of Statistics Singapore|2024|National, by dwelling type|Air-conditioner ownership rates|

\---

## 2\. Workflow

!\[Analysis workflow](images/workflow.png)

1. Download the Landsat 9 scenes, the URA subzone and land use layers, and the SingStat population and HES tables.
2. Reproject all layers to SVY21 (EPSG:3414) and clip the rasters to Singapore (QGIS).
3. Calculate NDVI, brightness temperature, emissivity and LST in the Raster Calculator (Section 3).
4. Build a clear-sky mask from QA\_PIXEL and apply it to both LST and NDVI.
5. Intersect subzones with residential land use (dasymetric mask).
6. Run zonal statistics for mean LST, mean NDVI and clear-pixel count in each subzone, then validate against the official product (Section 4).
7. Join population and estimated air-conditioning access, then keep subzones with at least 500 residents and 20 clear pixels. This leaves 217 subzones holding 99.85% of residents.
8. Set heat thresholds (80th and 90th percentiles, and mean + 1 SD), then calculate exposure ratios and population-weighted means (Excel).
9. Run Spearman correlations and Mann-Whitney U tests (SPSS v31, Section 7).
10. Run global Moran's I and LISA (GeoDa 1.22, Section 6).
11. Produce maps (QGIS print layouts and 3D view), charts (Excel) and tables.

\---

## 3\. Land surface temperature derivation

All calculations were run in the QGIS Raster Calculator at 30 m on a 1,792 by 1,152 pixel grid (EPSG:3414), following Avdan and Jovanovska (2016).

**Band 10 constants from the Level-1 metadata (MTL) file**

|Constant|Value|
|-|-|
|RADIANCE\_MULT\_BAND\_10 (ML)|3.8000 × 10⁻⁴|
|RADIANCE\_ADD\_BAND\_10 (AL)|0.10000|
|K1\_CONSTANT\_BAND\_10|799.0284|
|K2\_CONSTANT\_BAND\_10|1329.2405|

**Equations**

|Step|Equation|
|-|-|
|Top-of-atmosphere radiance|L = ML × DN + AL|
|Brightness temperature (K)|BT = K2 / ln(K1 / L + 1)|
|Surface reflectance (Bands 4 and 5)|ρ = DN × 0.0000275 − 0.2|
|NDVI|(ρNIR − ρRed) / (ρNIR + ρRed), limited to −1 to 1|
|Proportion of vegetation|Pv = 0 where NDVI < 0.2; Pv = ((NDVI − 0.2) / 0.3)² where NDVI is 0.2 to 0.5; Pv = 1 where NDVI > 0.5|
|Emissivity|ε = 0.986 + 0.004 × Pv|
|Land surface temperature (°C)|LST = BT / (1 + (λ × BT / ρ) × ln ε) − 273.15|

In the final equation, λ = 10.895 µm (the Band 10 effective wavelength) and ρ = 14,388 µm K.

**Cloud mask:** a pixel was kept only where QA\_PIXEL equals 21824 (clear land) or 21952 (clear water). Both layers were masked: LST\_final = LST / clear and NDVI\_final = NDVI / clear.

**Output ranges**

|Layer|Range|
|-|-|
|Brightness temperature|291.6 to 307.8 K|
|Emissivity|0.986 to 0.990|
|LST, clear-sky pixels|21.5 to 35.7°C|
|LST, subzone means (n = 217)|26.4 to 31.2°C; mean 29.4°C; SD 0.87°C|

\---

## 4\. Validation against the official product

!\[Derived LST against official Level-2 surface temperature](images/validation\_scatter.png)

Mean derived LST against mean official Collection 2 surface temperature, for subzones with at least 20 valid official pixels (Pearson's r = 0.94, n = 214). The official product reads 10.8°C higher on average because it includes atmospheric correction. The strong correlation shows that the ranking of subzones, which all the thresholds rely on, is preserved. Official values were converted as ST\_B10 × 0.00341802 + 149 − 273.15.

The official product was not used for the main analysis because it had permanent gaps over northern Singapore.

\---

## 5\. Distribution of subzone temperature

!\[Histogram of mean subzone LST](images/lst\_histogram.png)

Mean residential daytime surface temperature across 217 subzones. Mean 29.42°C, median 29.50°C, standard deviation 0.87°C, range 26.4 to 31.2°C. For reference, the hottest fifth threshold is 30.13°C and the hottest tenth is 30.52°C.

\---

## 6\. Spatial autocorrelation

**Spatial weights (first-order Queen contiguity, GeoDa 1.22)**

|Property|Value|
|-|-|
|Observations|217|
|Minimum neighbours|1|
|Maximum neighbours|9|
|Mean neighbours|4.96|
|Median neighbours|5|
|Subzones with no neighbours|0|

**Global Moran's I for mean subzone LST**

|Statistic|Value|
|-|-|
|Moran's I|0.461|
|Expected I|−0.0046|
|Standard deviation (permutation)|0.0454|
|z-value|10.21|
|Pseudo p-value (999 permutations)|0.001|

!\[Moran's I scatter plot](images/moran\_scatter.png)

**Local Moran's I cluster counts at three significance levels (99,999 permutations)**

|Category|p < 0.05|False discovery rate (p ≤ 0.0085)|Bonferroni (p ≤ 0.00023)|
|-|-|-|-|
|High-High (hot spot)|33|20|7|
|Low-Low (cold spot)|26|15|4|
|Low-High|9|1|0|
|High-Low|4|1|0|
|Not significant|145|180|206|

!\[LISA significance map](images/lisa\_significance.png)

The report maps the false discovery rate result (Benjamini and Hochberg, 1995). It balances the risk of false positives across 217 local tests without being as strict as the Bonferroni bound.

\---

## 7\. Statistical tests

Non-parametric tests were used because the variables were not normally distributed. All tests are two-tailed.

**Spearman's rank correlations (n = 217)**

|Variable pair|ρ|p|
|-|-|-|
|LST and NDVI|−0.654|< 0.001|
|LST and estimated air-conditioning access|−0.108|0.113|
|LST and share of residents in HDB flats|0.085|0.214|
|LST and share in 1 and 2-room HDB flats|−0.041|0.551|
|LST and share aged 65 and over|0.399|< 0.001|
|NDVI and estimated air-conditioning access|0.172|0.011|
|NDVI and share in HDB flats|−0.199|0.003|
|Air-conditioning access and share in HDB flats|−0.837|< 0.001|

**Mann-Whitney U tests**

|Comparison|Group (n)|Median|Mean rank|U|Z|p|
|-|-|-|-|-|-|-|
|LST: HDB-dominant against private-dominant subzones|HDB 80% or more (105)|29.54°C|90.78|2858|−1.778|0.075|
||HDB 20% or less (65)|29.27°C|76.97||||
|Air-conditioning access: hottest fifth against other subzones|Hottest fifth (44)|85.24%|105.43|3649|−0.422|0.673|
||Other subzones (173)|85.25%|109.91||||

Mixed subzones (n = 47) were left out of the first test. Their median LST was 29.79°C.

Full SPSS output:

* [All Spearman correlations and Mann-Whitney U tests](outputs/spss_output.pdf)
* [NDVI correlations, rerun after cloud masking](outputs/spss_output_ndvi_update.pdf) (these replace the NDVI results in the first file)

**Estimated air-conditioning access**

AC access (%) = Σ (residents in each dwelling type × ownership rate for that type) / total residents

Ownership rates used: 1 and 2-room HDB 32.6%; 3-room 70.4%; 4-room 82.3%; 5-room and executive 89.4%; HUDC 89.4%; condominiums and other apartments 97.8%; landed 98.5%; other dwellings 81.9% (national average). Subzone values ranged from 47.0% to 98.5%.

\---

## 8\. Software

|Software|Version|Used for|
|-|-|-|
|QGIS|3.44|Raster processing, zonal statistics, joins, maps and 3D view|
|Microsoft Excel|365|Thresholds, exposure ratios, population-weighted means and charts|
|IBM SPSS Statistics|31|Spearman correlations and Mann-Whitney U tests|
|GeoDa|1.22.1|Spatial weights, global Moran's I and LISA|

\---

## 9\. References

Anselin, L. (1995) ‘Local Indicators of Spatial Association—LISA’, Geographical Analysis, 27(2), pp. 93-115. doi:10.1111/j.1538-4632.1995.tb00338.x.

Avdan, U. and Jovanovska, G. (2016) ‘Algorithm for Automated Mapping of Land Surface Temperature Using LANDSAT 8 Satellite Data’,  Journal of Sensors, 2016, 1480307. doi:10.1155/2016/1480307.

Benjamini, Y. and Hochberg, Y. (1995) ‘Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing’, Journal of the Royal Statistical Society: Series B (Methodological), 57(1), pp. 289-300. doi:10.1111/j.2517-6161.1995.tb02031.x.

Department of Statistics Singapore (2024a) Singapore Residents by Planning Area/ Subzone, Age Group, Sex and Type of Dwelling. June 2024. Singapore: Department of Statistics. Available at: https://www.singstat.gov.sg/find-data/explore-data-themes/population/geographic-distribution/latest-news-data (Accessed: 2 December 2026).

Department of Statistics Singapore (2024b) Report on the Household Expenditure Survey 2023. Singapore: Department of Statistics. Available at: https://www.singstat.gov.sg/publication-resources/report-on-the-household-expenditure-survey-2023 (Accessed: 2 December 2026).

Moran, P.A.P. (1950) ‘Notes on continuous stochastic phenomena’, Biometrika, 37(1/2), pp. 17-23. doi:10.1093/biomet/37.1-2.17.

U.S. Geological Survey (2024) Landsat 9 OLI/TIRS Collection 2 Level-1 and Level-2 scenes, path 125 row 59, 13 March 2024. Sioux Falls, SD: USGS Earth Resources Observation and Science Center. doi:10.5066/P975CC9B; doi:10.5066/P9OGBGM6. Available at: https://earthexplorer.usgs.gov/ (Accessed: 16 November 2026).

Urban Redevelopment Authority (2019a) Master Plan 2019 Subzone Boundary (No Sea). Singapore: URA, via data.gov.sg Available at: https://data.gov.sg/datasets/d\_8594ae9ff96d0c708bc2af633048edfb/view (Accessed: 16 November 2026).

Urban Redevelopment Authority (2019b) Master Plan 2019 Land Use layer. Singapore: URA, via data.gov.sg Available at: https://data.gov.sg/datasets/d\_90d86daa5bfaa371668b84fa5f01424f/view (Accessed: 16 November 2026).



