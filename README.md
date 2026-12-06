# ArchiScale

A bilingual architectural feasibility and floor area scheduling web application.

## Quick start
Open `index.html` in a browser, or serve the folder using `python -m http.server 8000`. No dependencies or backend required. To publish on GitHub Pages, upload the files to a repository and configure Pages to deploy from the root of the main branch, subject to account eligibility.

## v0.1.0
- Editable floor schedule, independent GFA and additional FAR exclusions
- Building coverage and floor area ratio calculations
- Manual area-based and unit-based parking estimates, using a simple ceiling of the combined raw total
- Korean / English UI, JSON import/export, local browser save and print

## Limitations
All regulatory parameters are manually supplied. No automatic legal compliance, per-use rounding, unit allocation, height, CAD integration or 3D model is implemented. The construction area is an estimate of measured area plus extra construction area. Local browser storage may depend on browser settings; use JSON backups. Sample data is synthetic.

This software is intended for preliminary studies, not regulatory approval. Independently verify every applicable rule and exclusion.
