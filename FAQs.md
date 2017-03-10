# Frequently Asked Questions

**1. How do I add the toolbox?**

ArcMap -  open the ArcToolbox window pane, right click in the white space, and select `Add Toolbox`. From there, navigate to the folder that has the arcproject code in it and choose `wq-processing-toolbox.pyt` (single click), then click `Open`. The tools will be available in a toolbox called `ArcProject WQ toolbox`.

ArcGIS Pro -  go to the `Insert` tab, select the `Toolbox` dropdown and choose `Add Toolbox`. From there, navigate to the folder that has the arcproject code in it and choose `wq-processing-toolbox.pyt` (single click), then click `Open`. Afterward, the tools will be available from the `Geoprocessing` pane if you go to the `Toolboxes` view.

**2. How do I add a water quality transect to the database?**

First, the transects require two files - a raw water quality file from the sonde as well as a gps track. The gps track should be a series of points with field called `GPS_Date` and `GPS_Time`. These fields should be added by default and you won't need to mess with the file once it is exported from the differential correction software (Trimble pathfinder). These fields are important because the underlying code trys to match the water quality data with the gps point using the timestamp.

To add the transect to the database, open the `ArcProject WQ toolbox`, select the `Add WQ Data\ Add Transects` tool. 

**3. What if the data is not collected on slough with a reference transect?**

There is a placeholder code `WQT` for all records that don't belong to a specific transect.

You can also add new transect to the database by using the `ArcProject WQ toolbox\ Create New Sites \ New Transect Site` tool. If you add a new transect to the database, you should also consider updating the reference line. 

**4. How to update the reference route line?**

The reference line is shapefile that contains each of the transects as routes. Routes are simply linear features with measures and allow us to figure out the "river mile" for each of the water quality points. By convention, the route starts at the downstream end of the slough. The route roughly follows along the centerline of the slough. 

To add a new reference route, edit the reference line located at `arcproject-wq-processing\geo\ArcLinearReferenceRoute_Lines.shp` in the folder where the arcproject code was installed. This file can be updated by either appending an existing route or manually digitizing a new feature. Make sure to fill out the attribute table with the `SITECODE` that corresponds to the new transect.

**5. How do I change water quality points that are assigned to the wrong transect?**

To change the points, generate a map layer with the problem water quality points. Then, select the problem points and use the `Modify\ Modify SiteID for Selected Records` to transfer the selected points to a different transect.
