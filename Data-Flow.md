## Overview

![Data Flow Diagram](dataflow/2026-02-28.png)
*You can regenerate this diagram by pasting the [linked code](dataflow/2026-02-28.excalidraw) into [Excalidraw](https://www.excalidraw.com/).*

**Note**: Production is the only environment with the serializer.

## Files and sources



## Steps

### Step 1: Scraping

[Scraper code](https://github.com/ScottyLabs/cmumaps/tree/main/apps/dataflow/src/scraper)

S3 bucket link: <https://minio.scottylabs.org/browser/cmumaps>

Data sources:

- OSM Scraper uses the [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API) to scrape outside graph from OpenStreetMa.

- ESIM Scraper scrapes the [CMU Building ArcGIS layer](https://www.arcgis.com/home/item.html?id=0a8e645dc06d43f1b197b2ea2c2b876e).

- FMS Scraper scrapes the svgs from the [CMU FMS website](https://fmsystems.cmu.edu/FMInteract/ShowDrawingView.aspx?file_code=L0&bldgcode%2Bfloorcode%2Boptn=073%20%20%20%20%20%20%201%20%20%20&bldgcode=073%20%20%20%20%20%20%20&floorcode=1%20%20%20&act_code=Q).
  - Backup link: <https://www.cmu.edu/enterprise-space/database/index.html>

### Step 2: Generation

The [generator](https://github.com/ScottyLabs/cmumaps/tree/staging/apps/dataflow/src/generator)
takes in the scraped data and the serialized data as input and generates

- Rescale the svgs to fit in a [1920x1080](https://en.wikipedia.org/wiki/1080p) rectangle
    and converts them to `floorplans.json` file.

- Generates the inside graph from the `floorplans.json` file.

### Step 3: Deserialization

The S3 bucket json files are deserialized locally.

### Step 4: Visualization

The visualizer is used to place the data in geo-coordinates. It can also be used
to add new data, such as connections between rooms and POIs.

### Step 5: Serialization

The updated data are serialized to the S3 bucket.

### Step 6: Deployment

The S3 bucket files are deserialized in staging and production.
