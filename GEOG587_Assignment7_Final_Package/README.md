Urban Heat Inequality Index (UHEI) — Calgary

- GEOG 587 · Geospatial Project Management  
- University of Calgary · Fall 2025  
- Nathan Love | Student ID 30125054  
- Domain: Environment & Human Equality  

1 - Project Overview & Purpose

The Urban Heat Inequality Index (UHEI) measures disproportionate exposure to environmental heat across Calgary’s Community Statistical Areas (CSAs).  
It integrates land-surface temperature (LST), tree canopy coverage, and median household income to reveal how environmental and economic inequality intersect in a spatial context.

This indicator connects micro-climatic processes (urban-heat-island dynamics) with social determinants of health such as income and adaptive capacity.  
By visualizing where higher temperatures coincide with lower incomes and limited tree canopy, the project supports climate-resilience planning under Calgary’s ,State of Our City, framework through an explicit economic-justice lens.

Study Area: City of Calgary (CSA boundaries)  
Timeframe: 2022 – 2023  
Expected Outputs:  
- CSA-level maps of LST, canopy %, income, and UHEI  
- Summary tables and normalized index values (0–1)  
- Final indicator dataset (`UHEI_Lovel.csv`)  
Intended Users: City of Calgary planners, environmental analysts, and policy makers developing urban heat mitigation and tree-planting strategies.  

2 - Repository Layout


.
├── data/
│   ├── UHEI_Lovel.csv              # Combined dataset: LST, canopy %, median income (2022)
│   ├── metadata/
│       └── UHEI_Love_metadata.csv  # Field definitions and provenance
│
├── scripts/
│   ├── analysis/                   # ArcGIS Python scripts (.py or ArcPy snippets)
│   │   └── 01_calculate_UHEI.py
│   └── visualization/              # Symbology or map-export scripts
│       └── 01_generate_UHEI_map.py
│
├── map/                           # Maps
│   └── UHEI_map.jpg
│
├── LICENSE                         # Creative Commons (CC BY 4.0)
├── Citation.cff                    # Citation metadata
├── requirements.txt                # Python dependencies (if run outside ArcGIS)


3 - Coordinate Reference System (CRS) & Data Formats

- CRS: WGS 1984 UTM Zone 12N (`EPSG: 32612`)  
- Vector Format: ESRI Shapefile → GeoPackage → CSV (post-analysis)  
- Raster Format: GeoTIFF (LST raster from City of Calgary Open Data)  
- Exchange Format: CSV (tidy tabular data for sharing)

All layers were re-projected to a common CRS before processing and clipped to the municipal CSA boundary.


4a - Data Sources & Methods Summary

| Source | Description | Year | License | Access |

| City of Calgary – Urban Heat Raster Data | Mean Land Surface Temperature (LST) raster from Landsat imagery | 2021 | ODC BY 4.0 | [Link](https://data.calgary.ca/Environment/Urban-Heat-Raster-Data/bj46-u5ai/about_data) |

| City of Calgary – Tree Canopy 2022 | Percent canopy coverage by CSA | 2022 | ODC BY 4.0 | [Link](https://data.calgary.ca/Environment/Tree-Canopy-2022/mn2n-4z98/about_data) |

| City of Calgary – Equity Index (Median Income) | Median after-tax income by CSA | 2021 | ODC BY 4.0 | [Link](https://data.calgary.ca/Demographics/Calgary-Equity-Index-Median-Income/ntmc-5ss8) |

4b - Processing & Workflow (in ArcGIS Pro)

1. Data Pre-processing
   - Re-projected all layers to WGS 1984 UTM Zone 12N.  
   - Clipped LST and canopy layers to Calgary CSA boundaries.  
   - Calculated mean LST per CSA using Zonal Statistics as Table.  

2. Canopy Coverage Calculation
   - Intersected Tree Canopy polygon with CSA boundary.  
   - Computed percentage canopy coverage:   
     'Pct_Canopy = (Canopy Area / CSA Area) × 100'

3. Normalization & Indicator Computation
   - Scaled all variables to 0–1.  
   - Calculated final UHEI as weighted index:  
     'UHEI = 0.6 × LST_norm + 0.4 × (1 − Canopy_norm)'

4. Visualization
   - Symbolized all maps with graduated colour (Natural Breaks, 5 classes).  
   - Exported CSA-level maps for LST, Canopy, Income, and UHEI.


5 - Field Dictionary

| Field Name | Description | Type | Units | Notes |

| 'AREA_ID' | Community Statistical Area (CSA) code (e.g., “42.NE”) | string | — | Unique CSA identifier |

| 'AREA_TYPE' | Boundary type | string | — | Always “CSA” |

| 'VALUE' | Median after-tax household income (2021) | float | CAD | City of Calgary Equity Index |

| 'Pct_Canopy' | Percent tree canopy coverage within CSA | float | % | City of Calgary Tree Canopy 2022 |

| 'tLST' | Normalized mean land surface temperature | float | 0–1 | City of Calgary Urban Heat Raster |

| 'MEAN' | Mean LST (°C) before normalization | float | °C | Derived from LST raster |

| 'intCAN' | Normalized canopy index | float | 0–1 | Derived from Pct_Canopy |

| 'UHEI' | Urban Heat Inequality Index | float | 0–1 | 0 = low inequality, 1 = high inequality |

| 'CSA_Area' | Total area of CSA polygon | float | m² | Calculated in ArcGIS |

| 'Shape_Length' | Polygon perimeter | float | m | Geometry attribute |

| 'Shape_Area' | Polygon area | float | m² | Geometry attribute |


6 - License & Citation

License:
This repository is released under the Creative Commons Attribution 4.0 International (CC BY 4.0) License.  
Full text: <https://creativecommons.org/licenses/by/4.0/>

Attribution of Original Data
All source data © City of Calgary, licensed under the Open Government License – City of Calgary (ODC BY 4.0).

Citation
- Love, N. (2025). *Urban Heat Inequity Index (UHEI) – Calgary Data Package v1.0 [Data set].  
- University of Calgary – GEOG 587 Geospatial Project Management. CC BY 4.0.  
- <https://github.com/nathanlove/UHEI_Calgary>

---

7 - Reproducibility & Workflow Notes

- Software: ArcGIS Pro 3.x with Python Script Editor (ArcPy).  
- Processing Environment: All analyses performed within ArcGIS Pro; no external scripts used.  
- Workflow Documentation: Geoprocessing history and Python scripts archived in the ArcGIS project file.  
- Determinism: No random processes; results are repeatable given identical inputs.  
- Data Integrity: All inputs re-projected to a common CRS and validated for matching CSA IDs.  
- Outputs: Tidy CSV (`UHEI_Lovel.csv`) and maps in 'docs/figures/'.

---

8 - FAIR & CARE Principles

FAIR
| Principle | Implementation |

| Findable | Descriptive README and metadata included |

| Accessible | Public GitHub repo + open license |

| Interoperable | Open formats (CSV, TIFF, GeoPackage) |

| Reusable | Documented sources, methods, and field definitions |

CARE
No Indigenous or culturally sensitive data were used.  
Future projects using community-level data will follow CARE guidelines (collective benefit, authority, responsibility, ethics).


9 - Quick Start Guide (ArcGIS Pro)
   
1. Open ArcGIS Pro and set the project workspace to the repo folder.  
2. Add the CSA boundary layer and data/UHEI_Lovel.csv.  
3. Run the ArcGIS Script Tools in order:
   - Zonal Statistics as Table (mean LST per CSA)  
   - Join Field (merge income and canopy data)  
   - Calculate Field (normalization + UHEI formula)  
4. Symbolize the UHEI field using graduated colour (Natural Breaks, 5 classes).  
5. Export final map and data.


10 - Repository Status & Self-Audit Checklist

| Criterion | Description | Status |
| README Completeness | Overview, structure, CRS, sources, methods, field dictionary, license | Check
| Data Package | Clean CSV + metadata + workflow documentation | Check
| Licensing & Attribution | CC BY 4.0 + City of Calgary ODC BY acknowledged | Check
| Professionalism  | Consistent naming, organization, and visual clarity | Check


Acknowledgements
Developed by Nathan Love for GEOG 587 – Geospatial Project Management at the University of Calgary.  
All base data City of Calgary (Open Government License – ODC BY 4.0).
