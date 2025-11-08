<img width="1240" height="555" alt="image" src="https://github.com/user-attachments/assets/a0ebff79-05f0-42be-9087-dfff749963ca" />

# Steps

## Step 1

The data acquisitor [insert folder link] is responsible for

- Scraping the outside graph from OSM
- Scraping building outlines from [ESIM](https://services3.arcgis.com/Ew9YqyisUrOy56R6/ArcGIS/rest/services/CMU_Building_Features_Public_View/FeatureServer/2/query?where=1%3D1&fullText=&objectIds=&geometry=&geometryType=esriGeometryEnvelope&inSR=&spatialRel=esriSpatialRelIntersects&resultType=none&distance=0.0&units=esriSRUnit_Meter&outDistance=&relationParam=&returnGeodetic=false&outFields=*&returnGeometry=true&returnCentroid=false&returnEnvelope=false&featureEncoding=esriDefault&multipatchOption=xyFootprint&maxAllowableOffset=&geometryPrecision=&outSR=&defaultSR=&datumTransformation=&applyVCSProjection=false&returnIdsOnly=false&returnUniqueIdsOnly=false&returnCountOnly=false&returnExtentOnly=false&returnQueryGeometry=false&returnDistinctValues=false&cacheHint=false&collation=&orderByFields=&groupByFieldsForStatistics=&returnAggIds=false&outStatistics=&having=&resultOffset=&resultRecordCount=&returnZ=false&returnM=false&returnTrueCurves=false&returnExceededLimitFeatures=true&quantizationParameters=&sqlFormat=none&f=pgeojson&token=)
- Extracting polygons from the floorplans in the [FMS Website](https://fmsystems.cmu.edu/FMInteract/ShowDrawingView.aspx?file_code=L0&bldgcode%2Bfloorcode%2Boptn=073%20%20%20%20%20%20%201%20%20%20&bldgcode=073%20%20%20%20%20%20%20&floorcode=1%20%20%20&act_code=Q)
    - Link each polygon with a room name, type, etc.
        - [Full type definition](https://github.com/ScottyLabs/cmumaps/blob/main/packages/common/src/types/roomTypes.ts#L37-L70)
    - Generate graphs from the polygons
    - Useful file: https://github.com/ScottyLabs/cmumaps-data-visualization-deprecated/blob/main/public/python/api/walkway_detection.py
- And store all data in JSON files in [S3 buckets](https://minio.scottylabs.org/browser/cmumaps)

## Step 2

The [deserializer](https://github.com/ScottyLabs/cmumaps/tree/main/apps/data/floorplans/deserializer) will read the JSON data from S3 bucket and populate the database in Staging. 

## Step 3

In this step, the [visualizer](https://www.notion.so/CMU-Maps-Data-Visualizer-Documentation-20396192554c80ac9daee627cd3f852b?pvs=21) in Staging allows us to visually verify the integrity of the graph and polygons. Then, the visualizer allows the floor to be placed in geo coordinates. 

[TODO: more explanation coming soon]

*Note: we want to do this step in staging so users will not see unplaced floor data.*

## Step 4

The [serializer](https://github.com/ScottyLabs/cmumaps/tree/main/apps/data/floorplans/serializer) will read from the database and serialize the data to JSONs in S3 bucket. 

## Step 5

The deserializer will read the JSON data from S3 bucket and populate the database in Prod.

## Step 6

The visualizer in Prod allows us to quickly add POIs (points of interest) that users can immediately see.

# Data Flow History 

## October 28, 2025

[cmumaps-data-flow.excalidraw.json](https://github.com/user-attachments/files/23433768/cmumaps-data-flow.excalidraw.json)

<img width="1405" height="612" alt="image" src="https://github.com/user-attachments/assets/ad13206d-61d9-444e-bb37-740d1daa627b" />

## August 2, 2025

[cmumaps-data-flow.excalidraw.json](https://github.com/user-attachments/files/23433944/cmumaps-data-flow.excalidraw.json)

<img width="1405" height="612" alt="image" src="https://github.com/user-attachments/assets/9c201238-b2aa-4418-93ec-e5bcaeaac63f" />

## June 19, 2025

[cmumaps-data-flow.excalidraw.json](https://github.com/user-attachments/files/23433949/cmumaps-data-flow.excalidraw.json)

<img width="1405" height="612" alt="image" src="https://github.com/user-attachments/assets/83affefe-5660-407b-8a75-df78bb37bd01" />

## May 16, 2025

[cmumaps-data-flow.excalidraw.json](https://github.com/user-attachments/files/23433950/cmumaps-data-flow.excalidraw.json)

<img width="1408" height="523" alt="image" src="https://github.com/user-attachments/assets/3b340d9d-8344-409c-a819-2f1f55609efc" />