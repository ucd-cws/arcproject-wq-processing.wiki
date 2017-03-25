# ArcProject Water Quality Tools FAQ

### Can we share the layers as a shape file?
Yes, the easiest way is probably to not do a full map generation, but to use the Map Layer - Full Month or Map Layer - Single Day tools, which will output a layer into your map to review, then to use the built-in ArcGIS Export tools (from right click on the layer, then Data, then Export) to create the shapefile version.

### Do any of the drop down mapping functions produce different data, or just different symbology?
Just different symbology. We partially did it this way because of ease of coding, and partially for the extra benefit of having them each serve as a form of data export.

### Can we export the formatted data for numerical/spatial analysis and additional plotting?
It depends what formatted data you're referring to. If you'd like to do additional analysis of the data in a coding environment, I highly recommend that you use libraries for R (RSQLite - downloadable package) and Python (sqlite - part of standard library) that provide access directly to the database from those languages - that's going to have the least manual coding. It may also be possible to use the code we've already built to pull the data into data frames usable in each of these languages - you just need to load our code to do it - if that's something you're interested in, let's talk. Regardless, there are ways to export the data tables in ways that can be loaded in R, Excel, and elsewhere.