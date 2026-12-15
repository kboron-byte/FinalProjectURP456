# Final Project – URP 456: Land Development Parcel Screening Tool

## Overview
This project's goal is to create an ArcGIS Pro parcel screening tool that helps land developers evaluate potential parcel investments based on net developable acreage, land use, and estimated trip generation.

## How to Run
1. Download or access all required input datasets and place your `.pyt` toolbox in your ArcGIS Pro project/workspace.
2. Open **ArcGIS Pro**, open the **Catalog** pane, add the `.pyt` toolbox, and double-click the screening tool to open its dialog.
3. Fill in the required parameters below and run the tool.
4. Wait for the tool to finish running; outputs will be saved to the **Output Folder** you specify.

### Parameters
* **Target Parcels CSV (`CSV File`, Required):** A `.csv` file listing the Parcel Identification Numbers (PINs) of the parcels being evaluated in column 1. Has to be a .csv cannot be .xslx file
* **Parcels Real Estate (`Feature Layer` – Polygon, Required):** Parcel polygon dataset (`ParcelsRealEstate_UpdatedCoord`) with updated coordinates.
* **Elevation Raster (`Raster Layer`, Required):** Projected elevation raster (`USGS_13_n42w08_ProjectRaster`) used for terrain/elevation screening.
* **Output Folder (`Folder`, Required):** Directory where the tool saves generated output files.
* **Optional Parameters:** Remaining parameters are optional and not required for basic execution. You can insert any Floodplain data that is available. 

### AI Disclosure
AI was used for the map book which was much more complicated than I anticipated. What it does is that it opens a pdf in your output folder of a premade layout that is ran through a for loop which creates an individual page screening each parcel and adjusting the map frame and updates a layout text.
An Example of a prompt that I used AI to help me was "Help me create an Map PDF notebook for the following code", and it created a code for the map book which worked partially by outputting a whole pdf map book for my ten parcels that I selected. However, I had to setup the interactive title and the legend and compass and so forth. I was also getting errors initially so I asked AI to help resolve those errors and it gave me a try/except function to handle any errors that were detected in the code. In response to what the code gave me I changed any neccessary information like outputs or the exact names of columns or rows I was refferring to from a data attribute table in order so that the code works. 
