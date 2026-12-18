# Guangdong DEM fusion experiment data

This repository contains the NumPy arrays from the Guangdong `500m-3sigma` experiment with 13 input features. The `500m` setting refers to ATL08 sample thinning. This is the per-source dataset version. The later fusion-pair split uses the separate `500m-3sigma-paired` dataset.

## Files

Each DEM (ASTER, NASADEM, AW3D30, and TanDEM-X 30 m, abbreviated TAN30) has four files.

| Filename pattern | Contents |
| --- | --- |
| `<DEM>_X_train.npy` | Training feature matrix (13 columns) |
| `<DEM>_X_test.npy` | Held-out feature matrix (13 columns) |
| `<DEM>_y_train.npy` | Training elevation residuals in metres |
| `<DEM>_y_test.npy` | Held-out elevation residuals in metres |

Within each DEM and split, feature rows and residuals correspond by index. Residuals are defined as ATL08 reference elevation minus source DEM elevation. Splits are source-specific, so rows across DEMs should not be treated as shared locations.
