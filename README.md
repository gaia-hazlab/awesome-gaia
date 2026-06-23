# Awesome GAIA [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of software around **climate-compounded geohazards** built by
> [GAIA HazLab](https://gaia-hazlab.github.io) — predicting, in real time, the susceptibility
> of landslides, liquefaction/ground failures, and floods in the critical zone.

The repositories below are organized to mirror the GAIA
[digital-twin framework](https://gaia-hazlab.github.io/book/digital-twin-overview): a
**DataHub** that stages observations, a **ModelHub** of susceptibility and surrogate models,
hazard detection and sensing, and the agentic-AI and knowledge tooling that ties them
together. See the [DataHub Integration Guide](https://gaia-hazlab.github.io/book/datahub-integration-guide)
for how these pieces are meant to fit together.

## Contents

- [DataHub — staging & catalogs](#datahub--staging--catalogs)
- [ModelHub — susceptibility, surrogates & digital twins](#modelhub--susceptibility-surrogates--digital-twins)
- [Forecasting & AI weather](#forecasting--ai-weather)
- [Hazard detection & sensing](#hazard-detection--sensing)
- [Agentic AI, knowledge & translation](#agentic-ai-knowledge--translation)
- [Compute & infrastructure](#compute--infrastructure)
- [Use cases](#use-cases)
- [Project site & meta](#project-site--meta)

## DataHub — staging & catalogs

The data backbone: a `s3://cresst` object store (COG/Zarr/Parquet), static STAC catalogs on
GitHub, and a staging CLI.

- [gaia-cli](https://github.com/gaia-hazlab/gaia-cli) — Prototype data-staging CLI: `gaia stage prism|hrrr|synoptic|all` clips an AOI/time range from multiple providers, harmonizes to standardized names/units/CRS, and writes a Zarr `DataTree`.
- [catalog](https://github.com/gaia-hazlab/catalog) — Interactive Leaflet web map of Washington-state geohazard sensors and context layers, published at [gaia-hazlab.github.io/catalog](https://gaia-hazlab.github.io/catalog).
- [solus-stac](https://github.com/gaia-hazlab/solus-stac) — STAC catalog wrapping USDA **SOLUS100** soil properties (18 variables × 7 depths, 100 m) as `odc-stac`-loadable COGs.
- [prism-stac](https://github.com/gaia-hazlab/prism-stac) — STAC catalog for **PRISM** daily precipitation and mean temperature (800 m, CONUS).
- [precip-stac](https://github.com/gaia-hazlab/precip-stac) — STAC catalog for UW atmospheric-river precipitation products (4 km). *Work in progress.*
- [landlab-stac](https://github.com/gaia-hazlab/landlab-stac) — STAC catalog of co-registered 10 m surface inputs (soil, terrain, geotech, burn) for Landlab modeling.
- [gaia-data-downloaders](https://github.com/gaia-hazlab/gaia-data-downloaders) — Reproducible download notebooks for CONUS404 (incl. `SMOIS`/`TSLB`), HRRR, WRF-CMIP6, PRISM, Stage IV, USGS gauges, and more; documents the shared `s3://cresst` integration.
- [usgs-gauge-utils](https://github.com/gaia-hazlab/usgs-gauge-utils) — Utilities for querying USGS river-gauge stations. *Superseded — see gaia-cli / gaia-data-downloaders.*

## ModelHub — susceptibility, surrogates & digital twins

- [landslide-digital-twin](https://github.com/gaia-hazlab/landslide-digital-twin) — MVP cloud-native, daily-updating landslide-susceptibility digital twin coupling Landlab slope stability, PRISM weather, POLARIS soil, and AI weather forecasts.
- [landlab-debrisflow](https://github.com/gaia-hazlab/landlab-debrisflow) — Landlab pipeline for post-fire terrain, ecohydrology, and landslide/debris-flow probability (`LandslideProbability` Monte Carlo).
- [fire-debrisflow-ml](https://github.com/gaia-hazlab/fire-debrisflow-ml) — Post-fire raster data preparation and ML prediction of debris-flow / sediment change from soil, terrain, burn-severity, and land-cover layers.
- [da-seis-groundfailure](https://github.com/gaia-hazlab/da-seis-groundfailure) — Combining hydrology, seismology, and geotechnical engineering to predict earthquake liquefaction and ground failure.
- [gaia-nhsm-deagg](https://github.com/gaia-hazlab/gaia-nhsm-deagg) — USGS National Seismic Hazard Model disaggregation client; assembles gridded `(M, R, ε, PGA)` lookups for the downstream liquefaction surrogate.
- [shred-landlab-prototypes](https://github.com/gaia-hazlab/shred-landlab-prototypes) — Prototypes combining PySHRED and Landlab for spatiotemporal forecasting and reconstruction of geophysical systems.
- [seis-hydro-2-sed](https://github.com/gaia-hazlab/seis-hydro-2-sed) — Turning river discharge and seismic power into predictions of dynamic bedload sediment transport.

## Forecasting & AI weather

- [earth2studio-test](https://github.com/gaia-hazlab/earth2studio-test) — Experiments with NVIDIA Earth2Studio (GraphCast/AIFS/StormCast) for AI-driven weather forecasts that force the hazard models.

## Hazard detection & sensing

- [gaia-landslides-detect](https://github.com/gaia-hazlab/gaia-landslides-detect) — Detecting landslides from seismic monitoring.
- [mt-rainier-smart-sensing](https://github.com/gaia-hazlab/mt-rainier-smart-sensing) — Scripts to pull multi-sensor data at Mt. Rainier for monitoring multiple geohazards.

## Agentic AI, knowledge & translation

- [gaia-agentic-ai](https://github.com/gaia-hazlab/gaia-agentic-ai) — The GAIA HazLab agentic-AI project for autonomous data and analysis workflows.
- [gaia-skills](https://github.com/gaia-hazlab/gaia-skills) — Multi-disciplinary agentic instructions ("skills") shared across GAIA agents.
- [gaia-literature-kb](https://github.com/gaia-hazlab/gaia-literature-kb) — Graph-RAG knowledge base over multi-disciplinary geoscience literature (seismology, hydrology, geomorphology, atmospheric/soil sciences, tectonics, geophysical sensing).
- [gaia-translate-QA](https://github.com/gaia-hazlab/gaia-translate-QA) — Evaluation dataset for the GAIA Translator, the cross-disciplinary geoscience Q&A assistant.

## Compute & infrastructure

- [skypilot-hyak](https://github.com/gaia-hazlab/skypilot-hyak) — SkyPilot setup for running GAIA workloads on UW Hyak HPC resources.

## Use cases

- [gaia-stehekin-postfire-debrisflows](https://github.com/gaia-hazlab/gaia-stehekin-postfire-debrisflows) — Investigation of the 2025 Stehekin post-fire debris flows.

## Project site & meta

- [gaia-hazlab.github.io](https://github.com/gaia-hazlab/gaia-hazlab.github.io) — The GAIA HazLab website and documentation book (problem statement, digital-twin framework, hazards, DataHub/ModelHub/HazEvalHub).
- [awesome-gaia](https://github.com/gaia-hazlab/awesome-gaia) — This curated index.

## Contributing

New GAIA repository? Add it under the matching section with a one-line description, then place
it in the [project organization](https://gaia-hazlab.github.io/book/project-organization). For
data-producing repos, follow the
[DataHub Integration Guide](https://gaia-hazlab.github.io/book/datahub-integration-guide) so the
data is discoverable and provenance-tracked.
