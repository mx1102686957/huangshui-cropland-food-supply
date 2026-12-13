# Data dictionary

Every raster in this repository shares the same grid: Albers Conic Equal Area (Krasovsky 1940, central meridian
105°E, standard parallels 25°N and 47°N), 30 m pixels, 9,140 × 13,440 cells, upper-left corner at
x = −541,972.84375 m and y = 4,127,464.0 m. All GeoTIFFs are tiled and DEFLATE compressed.

---

## 01_Study_Area_Overview

| File | Type | No-data | Content |
|---|---|---|---|
| `StudyArea_Mask.tif` | uint8 | 0 | 1 = inside the basin (32,258,146 pixels, 29,032.3 km²), 0 = outside |
| `County_ID.tif` | uint16 | 0 | County code 1–19; the basin intersects 19 county-level units |
| `DEM_30m.tif` | float32 | −9999 | Elevation, m; range 1,657–4,945 m, mean 3,270 m |
| `LandUse_2025.tif` | uint8 | 0 | Land-use class 1–6 for 2025 |
| `County_Boundary_Albers.shp` (+ `.dbf`, `.shx`, `.prj`, `.cpg`) | vector | – | County boundaries; field `cid` links to `County_ID.tif`, field `name` gives the county name |

**County codes**

| Code | County | Code | County |
|---|---|---|---|
| 1 | Tianjun County | 11 | Ledu District |
| 2 | Qilian County | 12 | Chengbei District |
| 3 | Gangcha County | 13 | Chengxi District |
| 4 | Menyuan Hui Autonomous County | 14 | Chengdong District |
| 5 | Haiyan County | 15 | Chengzhong District |
| 6 | Datong Hui and Tu Autonomous County | 16 | Ping'an District |
| 7 | Huzhu Tu Autonomous County | 17 | Minhe Hui and Tu Autonomous County |
| 8 | Huangzhong District | 18 | Guide County |
| 9 | Gonghe County | 19 | Hualong Hui Autonomous County |
| 10 | Huangyuan County | | |

**Land-use classes** (identical in every land-use raster)

| Code | Class |
|---|---|
| 1 | Cropland |
| 2 | Forest |
| 3 | Grassland |
| 4 | Water body |
| 5 | Built-up land |
| 6 | Unused land |

**CSV fields**

- `AttributeTable_County_ID.csv`, `AttributeTable_LandUse_2025.csv`, `AttributeTable_StudyArea_Mask.csv` —
  `Layer, Value, Class, Color_HEX, Count_pixels, Area_ha, Area_km2, Percent, Definition`.
  `Count_pixels × 0.09 ha = Area_ha`.
- `StatsTable_DEM.csv` — `Layer, Description, Unit, Min, Max, Mean, Std, Valid_pixels, Area_ha, Area_km2,
  Color_ramp, Display_range`.
- `County_Boundary_FieldDictionary.csv` — description and unit of each shapefile field.

---

## 02_Agricultural_Zoning

| File | Type | No-data | Content |
|---|---|---|---|
| `Agricultural_Zone.tif` | uint8 | 0 | 1 = valley (< 2,400 m), 2 = foothill (2,400–2,800 m), 3 = alpine (> 2,800 m) |
| `AttributeTable_Agricultural_Zone.csv` | table | – | Area and share of each zone over the whole basin |

The zones are defined by elevation only; the cropland area within each zone, the anchor yield and the resulting
supply share are reported in `tables/Data_Support_Table.xlsx` (worksheets `B7_Zonal_Yield_Area` and
`B12_Fig2_Agricultural_Zones`).

---

## 03_Cropland_Evolution_2015_2020_2025

| File | Type | No-data | Content |
|---|---|---|---|
| `LandUse_2015.tif` | uint8 | 0 | Land-use class 1–6, 2015 |
| `LandUse_2020.tif` | uint8 | 0 | Land-use class 1–6, 2020 |
| `LandUse_2025.tif` | uint8 | 0 | Land-use class 1–6, 2025 |
| `AttributeTable_LandUse_3Periods.csv` | table | – | Area and share of each class in each period |

`AttributeTable_*.csv` uses the fields `Layer, Value, Class, Color_HEX, Count_pixels, Area_ha, Area_km2,
Percent, Definition`.

---

## 04_Grain_Supply_Pattern_2015_2020_2025

| File | Type | No-data | Content |
|---|---|---|---|
| `GrainSupply_2015.tif` | float32 | 0 | Productivity-equivalent supply, t ha⁻¹ of cropland, 2015 |
| `GrainSupply_2020.tif` | float32 | 0 | Same, 2020 |
| `GrainSupply_2025.tif` | float32 | 0 | Same, 2025 |
| `StatsTable_GrainSupply_3Periods.csv` | table | – | Min, max, mean, SD and valid area per period |
| `ClassBreaks_GrainSupply_3Periods.csv` | table | – | Class breaks at 1.5, 3.0, 4.5 and 6.0 t ha⁻¹, with area per class |

The supply value is the per-hectare capacity of a cropland pixel: zonal anchor yield × quality index, and is not
an observed yield. Cells outside cropland are 0.

**Known sentinel.** `GrainSupply_2015.tif` and `GrainSupply_2020.tif` each contain one pixel of −86,730.086
outside the cropland mask. It is a sentinel rather than a value, and it is the reason the corresponding
`StatsTable_GrainSupply_3Periods.csv` rows show a negative minimum and a standard deviation of about 42. Treat any
value below 0.5 t ha⁻¹ as no-data. The pixel does not enter any total reported in the manuscript.

---

## 05_Cropland_Scenarios_2035

| File | Type | No-data | Content |
|---|---|---|---|
| `LandUse_2035_ND.tif` | uint8 | 0 | Land-use class in 2035 under natural development |
| `LandUse_2035_CP.tif` | uint8 | 0 | Land-use class in 2035 under cropland protection priority |
| `LandUse_2035_UD.tif` | uint8 | 0 | Land-use class in 2035 under urban development priority |
| `AttributeTable_LandUse_Scenarios.csv` | table | – | Area and share of each class in each scenario |

The three rasters were produced by the PLUS model with the transition rules, neighbourhood weights and land
demand documented in worksheets `A1`–`A4` of `tables/Data_Support_Table.xlsx`.

---

## 06_Grain_Supply_Scenarios_2035

| File | Type | No-data | Content |
|---|---|---|---|
| `GrainSupply_2035_ND.tif` | float32 | 0 | Productivity-equivalent supply, t ha⁻¹, ND |
| `GrainSupply_2035_CP.tif` | float32 | 0 | Same, CP |
| `GrainSupply_2035_UD.tif` | float32 | 0 | Same, UD |
| `StatsTable_GrainSupply_Scenarios.csv` | table | – | Summary statistics per scenario |
| `ClassBreaks_GrainSupply_Scenarios.csv` | table | – | Area per supply class, per scenario |

---

## 07_P_Index_vs_NDVI_Comparison

| File | Type | No-data | Content |
|---|---|---|---|
| `P_Index_uint16_x0.0001.tif` | uint16 | 0 | Productivity index *P*; value = DN × 0.0001, range 0.098–1.000 |
| `NDVI_Mean_2015_2024.tif` | float32 | −9999 | Ten-year mean annual NDVI, 2015–2024 |
| `GrainSupply_Pmethod_2025.tif` | float32 | 0 | 2025 supply from P-ratio allocation, t ha⁻¹ |
| `GrainSupply_NDVImethod_2025.tif` | float32 | 0 | 2025 supply from NDVI-ratio allocation, t ha⁻¹ |
| `GrainSupply_Difference_PminusNDVI.tif` | float32 | 0 | P method minus NDVI method, t ha⁻¹ |
| `StatsTable_P_vs_NDVI.csv` | table | – | Summary statistics of each layer |
| `ClassBreaks_Supply_P_vs_NDVI.csv` | table | – | Area per supply class for the two methods |

**Scaling of the P index.** The index is distributed as unsigned 16-bit integers to keep the file small:

```
P = DN / 10000        (DN = 0 means no-data)
```

Rounding to 1 × 10⁻⁴ introduces at most 5 × 10⁻⁵ of error, which is below 0.005 % of any value and far below the
precision of the underlying expert scores and weights. To recover the floating-point product exactly as used in
the paper, divide by 10,000.

`StatsTable_P_vs_NDVI.csv` reports the statistics of the original floating-point layer; values computed from the
integer file differ only by that rounding.

---

## 08_Total_and_Effect_Decomposition

| File | Columns |
|---|---|
| `Figure7_Scenario_Supply_Change_Rate.csv` | `Scenario, Productivity_equivalent_output_10^4t, Management_factor_M, Adjusted_output_10^4t, Change_vs_2025` |
| `Figure8_Total_and_Effect_Decomposition.csv` | `Scenario, Cropland_area_ratio, Quality_index_ratio, Management_factor_M, Area_effect, Quality_effect, Management_effect, Total_change_rate, Total_output_t, Productivity_equivalent_t` |

`Scenario` takes the values `2035 ND`, `2035 CP` and `2035 UD`. The decomposition is multiplicative:
`total change = area ratio × quality ratio × M − 1`. `Change_vs_2025` and `Total_change_rate` are fractions, not
percentages.

---

## tables/

| File | Content |
|---|---|
| `Data_Support_Table.xlsx` | 23 worksheets: `00_README` (scope and conventions), `01_Verification` (27 checks of every value quoted in the manuscript against its source), `A1`–`A5` (PLUS inputs) and `B1`–`B16` (land-use structure, transition matrices, P index, zonal yields, county supply, decomposition, sensitivity, figure source data) |
| `T2_LandUse_Area_Summary.csv` | `Period, Land_use_type, Pixel_count, Area_ha, Area_10^4mu` for 2015, 2020, 2025 and the three 2035 scenarios |

The worksheet `00_README` of `Data_Support_Table.xlsx` explains the scope, units and pixel convention of every
worksheet, and `01_Verification` maps each number in the manuscript to the cell it came from.

---

## Units and constants

| Quantity | Unit | Note |
|---|---|---|
| Area | hm², km², 10⁴ mu | 1 mu = 1/15 ha; 1 × 10⁴ mu = 666.67 ha |
| Pixel area | 0.09 ha | 30 m × 30 m; 1 km² = 100 ha = 11,111 pixels |
| Supply | t ha⁻¹, 10⁴ t | per hectare of cropland; basin totals in 10⁴ t |
| Yield | t ha⁻¹ | anchor yield per zone: 6.5 valley, 5.65 foothill, 3.7 alpine |
| *P* index | dimensionless | 0.05–1 after zonal correction; distributed as ×10⁻⁴ integers |