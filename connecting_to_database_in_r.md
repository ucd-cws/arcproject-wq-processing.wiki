# Connecting to the Database in R
Though the ArcGIS toolbox provides convenience functionality for loading, mapping, and visualizing data,
the raw data in the database is also available for access from any language or tool that supports SQLite
databases. For example, Microsoft Access can connect to SQLite databases (after installing an ODBC driver)
and the free SQLiteStudio can serve as a full-featured interface for SQLite databases.

For those who prefer to work in R, the [`RSQLite`](https://cran.r-project.org/web/packages/RSQLite/index.html) package can provide direct access to SQLite databases,
allowing you to query the database and get results as a dataframe, or load entire tables, and do querying
and filtering using R's dataframe capabilities. The RSQLite package is installed directly by this toolset,
so you are ready to use it.

*Note*: This database includes extensive tools for interaction with data in Python. Get in touch with Nick Santos
if you plan to access data in Python for documentation on using the Python API.

## Connecting to the Database
First, make sure you have a connection to the X drive. Then, to connect to the database on the R command line
or in an editor, use the following code:

```R
library(RSQLite)
arcproject_wq <- dbConnect(SQLite(), "X:/ArcProject/ArcProjectData/water_quality_db.sqlite")
```

Now, if you want to see what tables are available, use:

```R
RSQLite::dbListTables(arcproject_wq)
```
Which should produce the following output:
```
[1] "grab_samples"      "profile_sites"     "regression"        "sites"             "vertical_profiles"
[6] "water_quality"    
```

Now, to read any of those tables, use the `RSQLite::dbReadTable` command, providing it the connection object `arcproject_wq`
and the name of the table you want to load as a character vector/string. For example, to load the `sites` table:

```R
sites <- RSQLite::dbReadTable(arcproject_wq, 'sites')
summary(sites)
```
This results in the following output showing us the properties of the data frame:
```
       id            name               code          
 Min.   : 1.00   Length:22          Length:22         
 1st Qu.: 6.25   Class :character   Class :character  
 Median :11.50   Mode  :character   Mode  :character  
 Mean   :11.50                                        
 3rd Qu.:16.75                                        
 Max.   :22.00   
```

Once you have the data loaded into a data frame, you can work with it as you normally would.

## Loading data practically
The data in the database is separated into parts (database normalization) that may not have direct meaning for those
unfamiliar with its structure. Most importantly, you may want to know either how to look up site IDs or how to join data
tables to get what you are interested in. For example, if we get a single record from the `water_quality` table using the
following command:

```R
single_wq <- RSQLite::dbGetQuery(arcproject_wq, 'select * from water_quality limit 1')
```

Note the change to use `dbGetQuery` instead of `dbReadTable` an that we provide a SQL query instead of a table name. This
basic query tells SQLite to send back a single record from the water quality table. If you plan to write much SQL to filter
data prior to loading it into R, I'd recommend looking for tutorials on the web. It's a simple but powerful data language.

If we take a look at the contents of `single_wq`, we'd see that the site_id column is an integer value that may not mean
anything to you, making it much harder to understand what data you're working with (thought the x and y coordinates and
spatial reference ID are provided too). What you might wish to do instead is use a join to add a site name field
and also filter the water quality records:

```R
cache_slough_wq <- RSQLite::dbGetQuery(arcproject_wq, 'SELECT * FROM sites LEFT JOIN water_quality ON sites.id = water_quality.site_id WHERE sites.code="CA"')
```

*Note*: This operation might take some time over wireless or VPN because it requires a full read of the `sites` and `water_quality`
tables. It's recommended you run this command while plugged into ethernet at CWS.

After running that command, if you view the resulting data frame, you'll see that the only records it contains are for the
Cache Slough site and that the name is added as a column to the data frame. If you wish to get a different site, load
and view the `sites` table and look for the corresponding site code. If you wish to access all water quality records, but include
similar site information, just remove everything from the `where` in the query and after it. For example:

```R
water_quality_with_site_names <- RSQLite::dbGetQuery(arcproject_wq, 'SELECT * FROM sites LEFT JOIN water_quality ON sites.id = water_quality.site_id')
```