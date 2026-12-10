# Assessing Urban Heat Around LA2028 Olympic Facilities
Final project for EDS220: Working with Environmental Data

### Authors
Code and analysis written by Oliver Witt.

Work produced for an assignment written by Carmen Galaz García.

### About
This repository contains code, data, and outputs necessary for assessing and mapping the relative heat of LA2028 Olympic Facilities.  Using Landsat surface temperature data, we aimed to assess which LA28 facilities are in locations that are significantly hotter or cooler than the average temperature of the Los Angeles urban area.

### Repository Structure
Data is housed in the "data" folder.  `la28.ipynb` contains all code and outputs for this project.

### Data
Satellite surface temperature data comes from Landsat Collection 2 Level-2 satellite surface data 
(U.S. Geological Survey. (n.d.). Landsat Collection 2 Level-2 [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).  This data can be downloaded [here](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2).

The data for this project also includes a list (CSV file) of all pre-existing land-based facilities that will be used for the 2028 Los Angeles Olympics, which can be found [here](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP).

The Los Angeles urban area polygons come from TIGER census area shape files (U.S. Census Bureau. (2026). TIGER/Line shapefiles: Urban areas [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html).  This data can be downloaded [here](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341)

### References
Landsat Collection 2 Level-2 surface temperature:

U.S. Geological Survey. (n.d.). Landsat Collection 2 Level-2 [Data set]. Microsoft Planetary Computer. https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

Los Angeles urban area:

U.S. Census Bureau. (2026). TIGER/Line shapefiles: Urban areas [Data set]. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html

The course:

Galaz García, C. (2026). EDS 220 - Working with Environmental Datasets [Course website]. Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/
