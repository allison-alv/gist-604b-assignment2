# QGIS Desktop GIS Projects
**Student:** Allison Alvarado  
**Course:** GIST 604B – Open Source GIS  
**Module:** Module 2 – QGIS Desktop GIS (Assignment 2)  
**University of Arizona**

## Project Description
This repository showcases my coursework and practical exercises completed in Geographic Information Systems (GIS) using QGIS 3.44.15. Across ten hands-on tutorials from the *QGIS Tutorials and Tips* curriculum, I worked with real-world spatial datasets to practice collecting, cleaning, analyzing, and presenting geographic data. Through these projects, I built foundational skills in vector and raster styling, coordinate reference system (CRS) transformations, table and spatial joins, spatial querying, OpenStreetMap data extraction, and print map layout design.

## Tools and Technologies
- **QGIS 3.44.15** (Desktop GIS software for spatial analysis, data management, and print layout design)
- **QuickOSM Plugin** (Used to query and download OpenStreetMap vector data directly into QGIS)
- **Microsoft Windows** (Operating system environment)
- **OpenStreetMap (OSM) & Tabular/CSV Datasets** (Real-world vector, raster, and spreadsheet data sources)

## What I Did
- **Configured Coordinate Systems & Map Layouts:** Reprojected spatial layers across Coordinate Reference Systems (CRS) and designed publication-ready maps with titles, legends, scale bars, and north arrows using QGIS Print Layout.
- **Managed Tabular Data & Joins:** Edited attribute tables, performed field calculations, imported X/Y coordinate CSV spreadsheets, and linked non-spatial tables to map features using table joins.
- **Styled Vector & Raster Layers:** Applied categorized and graduated symbology to vector features alongside singleband pseudocolor styling and analysis for raster datasets.
- **Executed Spatial Analysis:** Transferred attributes based on geographic relationships via spatial joins and isolated target features using spatial queries.
- **Extracted Open-Source Data:** Queried, filtered, and downloaded live OpenStreetMap vector datasets directly into QGIS using the QuickOSM plugin.

## How to View / Run
- **Prerequisites:** Install [QGIS](https://qgis.org/) (version 3.44.15 or compatible QGIS 3.x release) on Windows, macOS, or Linux, along with the **QuickOSM** plugin (`Plugins > Manage and Install Plugins > QuickOSM`).
- **Opening the Projects:** Clone or download this repository locally, launch QGIS, and open any `.qgz` or `.qgs` project file (`Project > Open...`) or load the included vector/raster layers directly into the map canvas.
- **Viewing Final Maps:** Exported map layouts (`.png` / `.pdf`) and tutorial outputs can be viewed directly within the repository folders or in your browser on GitHub.

## Completed Tutorials

Here are the 10 tutorials I completed from the [QGIS Tutorials and Tips](https://www.qgistutorials.com/en/index.html) curriculum:

 1. [Making a Map](https://www.qgistutorials.com/en/docs/3/making_a_map.html)
 2. [Working with Projections](https://www.qgistutorials.com/en/docs/3/working_with_projections.html)
 3. [Working with Attributes](https://www.qgistutorials.com/en/docs/3/working_with_attributes.html)
 4. [Importing Spreadsheets or CSV files](https://www.qgistutorials.com/en/docs/3/importing_spreadsheets_csv.html)
 5. [Basic Vector Styling](https://www.qgistutorials.com/en/docs/3/basic_vector_styling.html)
 6. [Basic Raster Styling and Analysis](https://www.qgistutorials.com/en/docs/3/basic_raster_styling_and_analysis.html)
 7. [Performing Table Joins](https://www.qgistutorials.com/en/docs/3/performing_table_joins.html)
 8. [Performing Spatial Joins](https://www.qgistutorials.com/en/docs/3/spatial_joins.html)
 9. [Performing Spatial Queries](https://www.qgistutorials.com/en/docs/3/spatial_queries.html)
10. [Searching and Downloading OpenStreetMap Data](https://www.qgistutorials.com/en/docs/3/downloading_osm_data.html)


## Repository Structure
```text
/
├── outputs/
│   ├── Basic_Raster_Styling_and_Analysis_Alvarado.png
│   ├── Basic_Vector_Styling_Alvarado.png
│   ├── Importing_Spreadsheets_or_CSV_files_Alvarado.png
│   ├── Performing_Table_Joins_Alvarado.png
│   ├── Searching_and_Downloading_OpenStreetMap_Data_alvarado.png
│   ├── making_a_map_alvarado.png
│   ├── performing_spatial_joins_alvarado.png
│   ├── performing_spatial_queries_alvarado.png
│   ├── working_with_attributes_alvarado.png
│   └── working_with_projections_alvarado.png
├── projects/
│   ├── Basic_Raster_Styling_and_Analysis_Alvarado.qgz
│   ├── Basic_Vector_Styling_Alvarado.qgz
│   ├── Importing_Spreadsheets_or_CSV_files_Alvarado.qgz
│   ├── Making_a_Map_Alvarado.qgz
│   ├── Performing_Spatial_Queries_Alvarado.qgz
│   ├── Performing_Table_Joins_Alvarado.qgz
│   ├── Searching_and_Downloading_OpenStreetMap_Data_alvarado.qgz
│   ├── performing_spatial_joins_alvarado.qgz
│   ├── working_with_attributes_alvarado.qgz
│   └── working_with_projections_alvarado.qgz
├── LICENSE
└── README.md
