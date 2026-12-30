# Road Connectivity in Northern Canada

**Replication and extension · Causal inference · Spatial econometrics · GIS**

This repository is a public-facing replication package in development for the study by [Stringer & Joanis (2022)](https://doi.org/10.7202/1094687ar) on road connectivity and socioeconomic outcomes in Northern Canada.

## Research Question

How does improved road connectivity affect employment, education, and local economic outcomes in remote and Northern communities?

## Empirical Design

The project reconstructs a longitudinal municipality-level panel across Canadian Census waves and combines geographic harmonization with transportation-network exposure measures.

The extension incorporates sequential treatment indicators into the TWFE difference-in-differences framework; staggered-treatment estimation following [Callaway & Sant’Anna (2021)](https://doi.org/10.1016/j.jeconom.2020.12.001) is in development.

**Methods:** `TWFE` · `Staggered DiD` · `Event Studies` · `GIS Buffers` · `Network Exposure`

## Repository Structure

- `notebooks/` — exploratory analysis and replication notebooks
- `src/` — reusable data-processing and estimation code
- `data/` — documentation for source data and derived datasets
- `figures/` — reproducible figures and maps

## Status

**Work in progress.** The public repository currently provides research design and a scaffold of scripts; the executable empirical replication and its data are not yet published. Data files are not committed until redistribution and licensing conditions are verified.

## Author

**Fabrizzio Rodriguez**  
MA Economics, University of Manitoba
