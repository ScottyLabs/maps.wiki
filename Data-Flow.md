## Overview

![Data Flow Diagram](dataflow/2026-02-28.png)
*You can regenerate this diagram by pasting the [linked code](dataflow/2026-02-28.excalidraw) into [Excalidraw](https://www.excalidraw.com/).*

### Notes

- Production is the only environment with the serializer.

## Steps

### Step 1: Scraping

- [Scraper code](https://github.com/ScottyLabs/cmumaps/tree/main/apps/dataflow/src/scraper)
  - OSM Scraper uses the [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) to scrape outside graph from OpenStreetMap
    and stores it in the S3 bucket `floorplans/outside-graph.json` file.

  - ESIM Scraper scrapes the [CMU Building ArcGIS layer](https://www.arcgis.com/home/item.html?id=0a8e645dc06d43f1b197b2ea2c2b876e)
    and stores it in the S3 bucket `floorplans/buildings.json` file.

  - FMS Scraper scrapes the svgs from the [FMS website](https://fmsystems.cmu.edu/FMInteract/ShowDrawingView.aspx?file_code=L0&bldgcode%2Bfloorcode%2Boptn=073%20%20%20%20%20%20%201%20%20%20&bldgcode=073%20%20%20%20%20%20%20&floorcode=1%20%20%20&act_code=Q) and stores it in the S3 bucket `floorplan-svgs/` folder.
    - Backup link: <https://www.cmu.edu/enterprise-space/database/index.html>

### Step 2

The svgs are rescaled to fit in a [1920x1080](https://en.wikipedia.org/wiki/1080p) rectangle.
The nodes and edges are generated. Info such as room aliases and more strict types are reattached to rooms.

### Step 3

The svgs are deserialized locally and placed in the visualizer to be in geo-coordinates.

### Step 4

The svgs are deserialized to and tested in staging.

### Step 5

The svgs are deserialized to and used in production.
