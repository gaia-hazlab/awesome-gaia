# awesome-gaia

A curated list of software repositories around climate-compounded geohazards.

> This list is used to populate the [GAIA Hazlab Research Software page](https://gaia-hazlab.github.io/book/research-software/)

## Contents

- [Seismic Analysis](#seismic-analysis)
- [Climate and Weather](#climate-and-weather)
- [Geohazards](#geohazards)
- [Data Processing](#data-processing)
- [Visualization](#visualization)
- [Contributing](#contributing)

## Seismic Analysis

- **[ObsPy](https://github.com/obspy/obspy)** - Python framework for processing seismological data. Provides parsers for common file formats, clients to access data centers and signal processing routines.
- **[SeisNoise.jl](https://github.com/tclements/SeisNoise.jl)** - Ambient seismic noise cross-correlation in Julia for seismic monitoring and imaging.
- **[NoisePy](https://github.com/mdenolle/NoisePy)** - Fast and easy computation of ambient seismic noise cross-correlation functions in Python.

## Climate and Weather

- **[xarray](https://github.com/pydata/xarray)** - N-D labeled arrays and datasets in Python for working with multi-dimensional climate and weather data.
- **[MetPy](https://github.com/Unidata/MetPy)** - Collection of tools in Python for reading, visualizing, and performing calculations with weather data.
- **[Climate Data Operators (CDO)](https://code.mpimet.mpg.de/projects/cdo)** - Collection of command line operators to manipulate and analyse climate and NWP model data.

## Geohazards

- **[PyGMT](https://github.com/GenericMappingTools/pygmt)** - Python interface for the Generic Mapping Tools (GMT) for processing geospatial and geophysical data.
- **[ISCE2](https://github.com/isce-framework/isce2)** - InSAR Scientific Computing Environment for processing Interferometric Synthetic Aperture Radar (InSAR) data.
- **[LiCSBAS](https://github.com/yumorishita/LiCSBAS)** - LiCSAR-based InSAR time series analysis package for detecting and monitoring ground deformation.

## Data Processing

- **[pandas](https://github.com/pandas-dev/pandas)** - Powerful data structures and data analysis tools for Python.
- **[Dask](https://github.com/dask/dask)** - Parallel computing library for analytics that scales from laptops to clusters.
- **[Apache Arrow](https://github.com/apache/arrow)** - Cross-language development platform for in-memory analytics.

## Visualization

- **[Matplotlib](https://github.com/matplotlib/matplotlib)** - Comprehensive library for creating static, animated, and interactive visualizations in Python.
- **[Plotly](https://github.com/plotly/plotly.py)** - Interactive graphing library for Python with publication-quality graphs.
- **[Bokeh](https://github.com/bokeh/bokeh)** - Interactive visualization library for modern web browsers.

## Contributing

We welcome contributions! To add a software package to this list:

1. Fork this repository
2. Add your software to the appropriate category (or propose a new category)
3. Use the format: `**[Software Name](link)** - Brief description of what it does.`
4. Ensure the software is relevant to climate-compounded geohazards research
5. Submit a pull request

### Format Guidelines

Each entry should follow this format:
```
**[Software Name](GitHub/GitLab/Repository URL)** - Clear, concise description (one sentence preferred).
```

Example:
```
**[ObsPy](https://github.com/obspy/obspy)** - Python framework for processing seismological data.
```

### Criteria

- Software should be actively maintained (or widely used)
- Must be relevant to climate, geohazards, or related fields
- Should be open-source or freely available
- Include a link to the source code repository or official website
