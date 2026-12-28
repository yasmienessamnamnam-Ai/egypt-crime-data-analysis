# Egypt Crime Data Mining & Geographic Analysis

Preprocessing and geographic analysis of about 533K Egypt crime records.

## Preprocessing
- Duplicate and missing-value handling
- Date parsing and validation
- Arabic category and governorate standardization
- Coordinate checks
- Result: about **533,719 rows × 19 columns**

## Geographic analysis
- 400,421 geocoded records across 28 governorates
- 3,496 unique coordinate pairs
- Folium interactive maps and weighted heatmap
- Cairo 25.33% and Giza 17.20% of records (42.52% together), with media-coverage bias documented as a limitation

## Notebooks
1. `01-cleaning-part1.ipynb`, `02-cleaning-part2.ipynb`, `03-cleaning-part3.ipynb` — data cleaning
2. `04-patterns.ipynb` — pattern analysis
3. `05-geographic-analysis.ipynb` — geographic analysis and maps
4. `06-hotspots.ipynb` — hotspot analysis
5. `conclusions.txt` — conclusions

## Tech stack
Python, pandas, NumPy, Folium, data visualization
