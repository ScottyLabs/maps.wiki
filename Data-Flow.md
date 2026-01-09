## Overview

![Data Flow Diagram](dataflow/2026-01-08.png)
*You can regenerate this diagram by pasting the [linked code](dataflow/2026-01-08.excalidraw) into [Excalidraw](https://www.excalidraw.com/).*

### Notes

- Production is the only environment with the serializer.

- When using the deserializer, make sure test locally, in staging, and then in prod.

## Steps From FMS to DB

Scraper scrapes the svgs from the FMS website. 