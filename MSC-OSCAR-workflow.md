## Introduction

[OSCAR/Surface](https://oscar.wmo.int/surface) is the World Meteorological Organization's official repository of WIGOS metadata for all surface-based observing stations and platforms.

As an NMHS, the [Meteorological Service of Canada](https://weather.gc.ca/) provides its station metadata to OSCAR on an ongoing basis to ensure station metadata is managed, authoritative and up to date from source.

This document will provide an outline of how we provide WIGOS metadata to OSCAR in an automated fashion.

## High level architecture

```
MSC station metadata repository  ->  produce WIGOS XML  ->  publish to OSCAR

        database                     YAML -> pygeometa          pyoscar
```

### Description
- script reads MSC databases to send YAML objects to pygeometa and creates WIGOS XML files on disk
- pyoscar publishes WIGOS XML files to OSCAR

## Requirements and tools

Python 3 is required. [Conda](https://docs.conda.io/en/latest/) or [venv](https://docs.python.org/3/library/venv.html) can be used if an isolated environment is required.

- [pygeometa](https://geopython.github.io/pygeometa): Python package to generate geospatial metadata.  WIGOS metadata is a supported standard
- [pyoscar](https://github.com/wmo-cop/pyoscar): Pythonic API to WMO OSCAR


## Workflow

```bash
# install pygeometa and pyoscar
pip install pygeometa pyoscar
```

## Contacts
- [Tom Kralidis](https://github.com/tomkralidis)
- [Thinesh Sornalingam](https://github.com/thineshsornalingam)