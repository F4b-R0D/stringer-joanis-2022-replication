# Road Connectivity in Northern Canada

**Replication and extension · Causal inference · Spatial econometrics · GIS**

This repository is the public-facing repository for a completed replication and extension of the study by [Stringer & Joanis (2022)](https://doi.org/10.7202/1094687ar) on road connectivity and socioeconomic outcomes in Northern Canada.

## Research Question

How does improved road connectivity affect employment, education, and local economic outcomes in remote and Northern communities?

## Empirical Design

The project reconstructed a longitudinal municipality-level panel across Canadian Census waves and combined geographic harmonization with transportation-network exposure measures.

The extension incorporated sequential treatment indicators into the TWFE difference-in-differences framework and applied staggered-treatment estimation following [Callaway & Sant’Anna (2021)](https://doi.org/10.1016/j.jeconom.2020.12.001), obtaining results consistent with the original study’s main findings.

**Methods:** `TWFE` · `Staggered DiD` · `Event Studies` · `GIS Buffers` · `Network Exposure`

## Repository Structure

- `notebooks/` — exploratory analysis and replication notebooks
- `src/` — reusable data-processing and estimation code
- `data/` — documentation for source data and derived datasets
- `figures/` — reproducible figures and maps

## Status

**Research completed (2026).** The public repository currently provides research design and a scaffold of scripts; the completed executable empirical replication and its data are not yet published. Data files are not committed until redistribution and licensing conditions are verified.

## Author

**Fabrizzio Rodriguez**  
MA Economics, University of Manitoba
