# Land Cover Classification of Sari County (Random Forest, Sentinel-2)

Supervised land cover classification of Sari County, Mazandaran, Iran, using a Random Forest classifier in Google Earth Engine (Python API).

![Land cover](outputs/landcover_sari.png)

## Goal
Build a complete classification workflow: features, training samples, model, accuracy assessment and area statistics.

## Data
- Sentinel-2 SR Harmonized median composite, June–August 2025 (cloud-masked with SCL)
- SRTM elevation and slope
- Training labels: ESA WorldCover 2021 (7 classes: tree cover, shrubland, grassland, cropland, built-up, bare/sparse, water)
- Boundary: FAO GAUL 2015 (level 2)

## Method
1. Features: 10 spectral bands, NDVI, NDWI, NDBI, elevation, slope
2. Stratified random sampling (300 points per class), split 70% training / 30% testing
3. Random Forest (100 trees) trained on the training samples
4. Accuracy assessment with a confusion matrix on the test samples
5. Area per class computed from pixel area

## Results
Overall accuracy 79.8%, kappa 0.76 (n = 564 test samples).

| Class | Producer's acc. | User's acc. | Area (km²) | Share |
|---|---|---|---|---|
| Tree cover | 0.93 | 0.87 | 1971.2 | 52.8% |
| Shrubland | 0.89 | 0.90 | 106.0 | 2.8% |
| Grassland | 0.52 | 0.59 | 605.6 | 16.2% |
| Cropland | 0.69 | 0.84 | 535.6 | 14.3% |
| Built-up | 0.85 | 0.68 | 271.5 | 7.3% |
| Bare/sparse | 0.78 | 0.78 | 190.9 | 5.1% |
| Water | 0.96 | 0.92 | 53.9 | 1.4% |

Grassland was the hardest class and was often confused with built-up, bare and shrubland; some cropland was classified as built-up. Compared with WorldCover, the model labels part of the eastern area as bare/sparse where WorldCover shows grassland (this area also had the highest surface temperatures in my LST project); this difference was not verified with field data.

## Limitations
- Labels come from WorldCover, itself a classification product with its own errors, so accuracy measures agreement with WorldCover, not with ground truth
- WorldCover is for 2021 while the imagery is from 2025
- Test samples were randomly split from spatially autocorrelated pixels, which can overestimate accuracy
- Class-balanced sampling means overall accuracy is not area-weighted
- The map shows salt-and-pepper noise in the north; no post-classification smoothing was applied
- Only one season was used

## How to run
`pip install -r requirements.txt`, run `earthengine authenticate`, set your own project ID and run `landcover_sari.ipynb`.