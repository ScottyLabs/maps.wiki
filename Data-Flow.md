## Overview

![Data Flow Diagram](dataflow/2026-02-28.png)
*You can regenerate this diagram by pasting the [linked code](dataflow/2026-02-28.excalidraw) into [Excalidraw](https://www.excalidraw.com/).*

### Notes

- Production is the only environment with the serializer.

- When using the deserializer, make sure to test locally and in staging before use in prod.
  - E.g: `graph.json and buildings.json`

## Deserialization Process for `floorplans.json`

### Step 1

The [scraper](https://github.com/ScottyLabs/cmumaps/tree/main/apps/dataflow/src/scraper) scrapes the svgs from the [FMS website](https://fmsystems.cmu.edu/FMInteract/ShowDrawingView.aspx?file_code=L0&bldgcode%2Bfloorcode%2Boptn=073%20%20%20%20%20%20%201%20%20%20&bldgcode=073%20%20%20%20%20%20%20&floorcode=1%20%20%20&act_code=Q) and stores it in the S3 bucket `floorplans/svgs` folder.

Backup link: https://www.cmu.edu/enterprise-space/database/index.html

### Step 2

The svgs are rescaled to fit in a [1920x1080](https://en.wikipedia.org/wiki/1080p) rectangle. 
The nodes and edges are generated. Info such as room aliases and more strict types are reattached to rooms.

### Step 3

The svgs are deserialized locally and placed in the visualizer to be in geo-coordinates.

### Step 4

The svgs are deserialized to and tested in staging.

### Step 5

The svgs are deserialized to and used in production.
