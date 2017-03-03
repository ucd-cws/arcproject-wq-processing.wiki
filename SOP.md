# Standard Operating procedure

## Summary

This SOP document will provide step by step instructions for loading a single month of water quality data into the data base, adding gain files, lab samples, correcting Chl values. This document assumes that everything is installed correctly and the user is familiar and comfortable with the basic operations in ArcMap and Rstudio.

## Step 1 - Organize data

All raw water quality data should be organized and archived in the ArcData folder

Example folder structure:

    Mon_Year
        - Arc_MMDDYR
            - Arc_MMDDYR_GPS
                - MMDDYR_PosnPnt.shp
                - MMDDYR_WQ_Trans.shp
                - MMDDYR_ZoopChlW.shp
            - Arc_MMDDYR_WQ
                - Arc_MMDDYR_SITE_WQT
                - Arc_MMDDYR_SITE_WQP_GAIN
        - Arc_MMDDYR
        - Datasheets
        - SummaryFiles


### Water Quality File Names
 The naming structure of the water quality files is important. The code uses the underscores in the file names to parse the site codes and the gain settings. It is very important to standardize all of the raw file names in the folder.

 Ex: ARC_012915_LH2_WQP_10 -
 - **ARC**: standard filename beginning
 - **012915**: sample date in MMDDYR format
 - **LH2**: site code for transect or profile
 - **WQP**: type of file either WQT for transect or WQP for profile
 - **10**: gain setting (for profiles) should be 0, 1, 10, or 100


  The third underscore part contains the site name and the fifth part contains the gain setting. The gain setting can be a mixture of text and numbers as the script strips out any letters. It must be a valid gain setting (0, 1, 10, 100). The site name can be any short string (but can't have any periods or other types of punctuation).


## Step 2 - Post Process GPS data

Use Trimble Pathfinder Office to post process (differential correct) the data collected by the GPS unit.



## Step 3 - Add data to the database

Open an ArcMap or ArcPro document that has the `ArcProject WQ toolbox` loaded or create a new document and add the toolbox.

### Add vertical profiles

1. Open `ArcProject WQ Toolbox`, `Add Data`, `Add Gain profile to database`
2. Add all vertical profile files by browsing to location where the raw water quality files are saved. The tool can process many water quality profile files at once.
3. Fill out the appropriate site id and gain setting for each file (note: dropdown menu is limited to profile sites currently in the database. Use the `Create New Sites\New Profile Site` tool to add a new site code). You can also try to automatically parse the site code and the gain settings by selecting `Fill in table by parsing filename`. You can adjust which part of the filename contains the site codes and the gain settings.
4. Click `Ok` to run the tool.
