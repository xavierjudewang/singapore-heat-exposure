# Who Feels the Heat? Supplementary Methods and Outputs

Supplementary material for *Who Feels the Heat? Heat, Housing and the Ability to Cool Down in Singapore*, submitted for BPLN0077 Urban Lab II: Spatial Analysis, UCL Bartlett School of Planning, 2026/27.



**Author:** Xavier Jude Ong



This repository contains the supplementary data. methods and statistical outputs used in the report _Who Feels the Heat? Heat, Housing and the Ability to Cool Down in Singapore._ It documents how land surface temperature was derived, how the results were checked against the official Landsat product, and how the spatial and statistical analysis were carried out. The materials are provided to make the analysis and its key decisions easier to follow and reproduce. 



## Contents

1. Data sources
2. Workflow
3. Land surface temperature derivation
4. Validation against the official product
5. Distribution of subzone temperature
6. Spatial autocorrelation
7. Statistical tests
8. Limitations
9. Software
10. References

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

![Analysis workflow](images/workflow.jpg)

1. Download the Landsat 9 scenes, the URA subzone and land use layers, and the SingStat population and HES tables.
2. Reproject all layers to SVY21 (EPSG:3414) and clip the rasters to Singapore (QGIS).
3. Calculate NDVI, brightness temperature, emissivity and LST in the Raster Calculator (Section 3).
4. Build a clear-sky mask from QA\_PIXEL and apply it to both LST and NDVI.
5. Intersect subzones with residential land use (dasymetric mask).
6. Run zonal statistics for mean LST, mean NDVI and clear-pixel count in each subzone, then validate against the official product (Section 4).
7. Population and estimated air-conditioning access were then joined to the subzone data. Subzones with fewer than 500 residents or fewer than 20 clear-sky pixels were excluded to reduce the influence of areas with limited population or insufficient temperature observations. This left 217 subzones, covering 99.85% of Singapore's resident population.
8. Set heat thresholds (80th and 90th percentiles, and mean + 1 SD), then calculate exposure ratios and population-weighted means (Excel).
9. Run Spearman correlations and Mann-Whitney U tests (SPSS v31, Section 7).
10. Run global Moran's I and LISA (GeoDa 1.22, Section 6).
11. Produce maps (QGIS print layouts and 3D view), charts (Excel) and tables.

\---

## 3\. Land surface temperature derivation

The LST calculation was carried out in QGIS using the Raster Calculator. The imagery was processed at 30 m resolution on a 1,792 x 1,152 pixel grid, using the SVY21 coordinate reference system (EPSG:3414). The calculation follows the method described by Avdan and Jovanovska (2016)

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

![Derived LST against official Level-2 surface temperature](images/validation\_scatter.png)

Mean derived LST against mean official Collection 2 surface temperature, for subzones with at least 20 valid official pixels (Pearson's r = 0.94, n = 214). The official product reads 10.8°C higher on average because it includes atmospheric correction. The derived and official LST values were strongly correlated (r = 0.94), suggesting that the two methods produce a broadly similar patterns across subzones. Although the absolute temperatures differ, the high correlation provides some confidence in using the derived values to compare relative temperature differences between subzones. Official values were converted as ST\_B10 × 0.00341802 + 149 − 273.15.

I initially considered using the official surface temperature product for the main analysis, however, the permanent data gaps over northern Singapore meant that some subzones could not be included consistently. Therefore, I used the LST values derived from the Level-1 imagery instead.

\---

## 5\. Distribution of subzone temperature

![Histogram of mean subzone LST](images/lst\_histogram.png)

Across the 217 subzones included in the analysis, mean daytime residential LST was 29.42°C, with a median of 29.50°C. Temperatures ranged from 26.4°C to 31.2°C, with a standard deviation of 0.87°C. The relatively narrow spread suggests that differences between subzones are not especially large in absolute terms, although the upper end of the distribution still identifies areas experiencing comparatively higher surface temperatures. The 80th and 90th percentile thresholds were 30.13°C and 30.52°C respectively.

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

![Moran's I scatter plot](images/moran\_scatter.png)

**Local Moran's I cluster counts at three significance levels (99,999 permutations)**

|Category|p < 0.05|False discovery rate (p ≤ 0.0085)|Bonferroni (p ≤ 0.00023)|
|-|-|-|-|
|High-High (hot spot)|33|20|7|
|Low-Low (cold spot)|26|15|4|
|Low-High|9|1|0|
|High-Low|4|1|0|
|Not significant|145|180|206|

![LISA significance map](images/lisa\_significance.png)

The maps in the report use the false discovery rate (FDR) results, following the Benjamini and Hochberg (1995) procedure. This was selected because the analysis involves 217 local tests, and the FDR approach provides a way to account for multiple comparisons while retaining more statistically significant clusters than the stricter Bonferroni correction.

\---

## 7\. Statistical tests

Non-parametric tests were used for the analysis because the variables did not meet the assumption of normality. Spearman's rank correlation was used to examine relationships between variables, while the Mann-Whitney U test was used to compare differences between groups. All tests were conducted using a two-tailed significance test.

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

The air-conditioning access figures should be interpreted as estimates rather than actual household-level measurements. National ownership rates for each dwelling type were applied to the population distribution within each subzone. This provides a way to estimate differences in access across areas, but it assumes that ownership patterns within each dwelling type are broadly similar across Singapore. Actual ownership may differ between neighbourhoods.

\---

## 8\. Limitations

There are several limitations to consider when interpreting the results.

* Satellite observation: The LST analysis is based on a single Landsat 9 acquisition from 13 March 2024. It represents surface temperatures under the conditions observed on that date and should not be treated as a measure of year-round heat exposure.
* Cloud cover: Cloud masking reduced the number of usable pixels in some subzones. The minimum clear-pixel threshold was applied to reduce the influence of areas with limited observations, but some spatial variation in data availability remains.
* Air-conditioning access: Access was estimated using national ownership rates by dwelling type rather than direct household-level data. The estimates may therefore not reflect differences in ownership between individual neighbourhoods.
* Surface temperature: Land surface temperature is not the same as the air temperature experienced by residents. It provides an indication of surface heating but does not directly measure indoor temperatures or personal thermal comfort.

These limitations should be considered when interpreting the relationships between temperature, housing characteristics and estimated cooling access.

\---

## 9\. Software

|Software|Version|Used for|
|-|-|-|
|QGIS|3.44|Raster processing, zonal statistics, joins, maps and 3D view|
|Microsoft Excel|365|Thresholds, exposure ratios, population-weighted means and charts|
|IBM SPSS Statistics|31|Spearman correlations and Mann-Whitney U tests|
|GeoDa|1.22.1|Spatial weights, global Moran's I and LISA|

\---

## 10\. References

Anselin, L. (1995) ‘Local Indicators of Spatial Association—LISA’, Geographical Analysis, 27(2), pp. 93-115. doi:10.1111/j.1538-4632.1995.tb00338.x.

Avdan, U. and Jovanovska, G. (2016) ‘Algorithm for Automated Mapping of Land Surface Temperature Using LANDSAT 8 Satellite Data’,  Journal of Sensors, 2016, 1480307. doi:10.1155/2016/1480307.

Benjamini, Y. and Hochberg, Y. (1995) ‘Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing’, Journal of the Royal Statistical Society: Series B (Methodological), 57(1), pp. 289-300. doi:10.1111/j.2517-6161.1995.tb02031.x.

Department of Statistics Singapore (2024a) Singapore Residents by Planning Area/ Subzone, Age Group, Sex and Type of Dwelling. June 2024. Singapore: Department of Statistics. Available at: https://www.singstat.gov.sg/find-data/explore-data-themes/population/geographic-distribution/latest-news-data (Accessed: 2 December 2026).

Department of Statistics Singapore (2024b) Report on the Household Expenditure Survey 2023. Singapore: Department of Statistics. Available at: https://www.singstat.gov.sg/publication-resources/report-on-the-household-expenditure-survey-2023 (Accessed: 2 December 2026).

Moran, P.A.P. (1950) ‘Notes on continuous stochastic phenomena’, Biometrika, 37(1/2), pp. 17-23. doi:10.1093/biomet/37.1-2.17.

U.S. Geological Survey (2024) Landsat 9 OLI/TIRS Collection 2 Level-1 and Level-2 scenes, path 125 row 59, 13 March 2024. Sioux Falls, SD: USGS Earth Resources Observation and Science Center. doi:10.5066/P975CC9B; doi:10.5066/P9OGBGM6. Available at: https://earthexplorer.usgs.gov/ (Accessed: 16 November 2026).

Urban Redevelopment Authority (2019a) Master Plan 2019 Subzone Boundary (No Sea). Singapore: URA, via data.gov.sg Available at: https://data.gov.sg/datasets/d\_8594ae9ff96d0c708bc2af633048edfb/view (Accessed: 16 November 2026).

Urban Redevelopment Authority (2019b) Master Plan 2019 Land Use layer. Singapore: URA, via data.gov.sg Available at: https://data.gov.sg/datasets/d\_90d86daa5bfaa371668b84fa5f01424f/view (Accessed: 16 November 2026).
