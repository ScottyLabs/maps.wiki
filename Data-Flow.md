## Overview

![Data Flow Diagram](dataflow/2026-01-08.png)
*You can regenerate this diagram by pasting the [linked code](dataflow/2026-01-08.excalidraw) into [Excalidraw](https://www.excalidraw.com/).*

### Notes

- Production is the only environment with the serializer.

- When using the deserializer, make sure test locally, in staging, and then in prod.

## Steps From FMS to DB

Scraper scrapes the svgs from the [FMS website](https://fmsystems.cmu.edu/FMInteract/ShowDrawingView.aspx?file_code=L0&bldgcode%2Bfloorcode%2Boptn=073%20%20%20%20%20%20%201%20%20%20&bldgcode=073%20%20%20%20%20%20%20&floorcode=1%20%20%20&act_code=Q). 