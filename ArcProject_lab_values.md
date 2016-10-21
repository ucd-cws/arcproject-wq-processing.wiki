# Lab values

Grab samples are processed in the lab for calibrating Chl values against the gain settings.

## Data Cleanup

Collect all the existing water quality lab results in a single comma separated values spreadsheet. Previously, the results have been captured in multiple excel spreadsheets without any data standardization and illegal headers.

These files are originally located in `X:\ArcProject\Arc_Heatmaps\Arc_Raw_Data_Files\Lab_Values`

## Data fields

| ORIGINAL            | MODIFIED     |
|---------------------|--------------|
| Date                | Date         |
| ID                  | ID           |
| Station             | Station      |
| SiteID              | SiteID       |
| Lab #               | LabNum       |
| EC (uS/cm)          | EC           |
| pH ()               | pH           |
| Turbidity (ntu)     | Turbidity    |
| TP (mg/L)           | TP           |
| TDP (mg/L)          | TDP          |
| PO4-P (mg/L)        | PO4P         |
| TN (mg/L)           | TN           |
| TDN (mg/L)          | TDN          |
| NH4-N (mg/L)        | NH4N         |
| NO3-N (mg/L)        | NO3N         |
| DOC (mg/L)          | DOC          |
| TN : TP (ratio)     | TNTP         |
| Chlorophyll-a (ppb) | ChlorophyllA |
| Pheophytin a (ppb)  | PheophytinA  |
| Pre HCl (Post HCl)  | PreHCl       |
| TSS (mg/L)          | TSS          |
| VSS (mg/L)          | VSS          |

## Standardization of missing values
Missing or Null values are standardized using `NA`

## Fields added to the water quality data frame

| Name	              | Type and Purpose                              |
|---------------------|-----------------------------------------------|
| WQ_SOURCE           | The source filename for the waterquality data |
| GPS_SOURCE          | The source filename for the GPS Data          |
| GPS_Date            | The Date from the GPS                         |
| GPS_Time            | The Time from the GPS                         |
| Date_Time           | Constructed DateTime (string) from GPS        |

## Data Sources

A new source field was added to store the filename of the original data

| Source                                    | Start Date | End Date   | Start Sample | End Sample |
|-------------------------------------------|------------|------------|--------------|------------|
| WaterSamples_From Dahlgren.csv            | 11/14/2012 | 4/4/2013   | Jch 1        | J ch 95    |
| Arc_Project_chl_values_July14_Dec14.csv   | 5/1/2013   | 12/19/2014 | J ch 100     | J718       |
| Dahlgen_ArcProject_Jan2015_March2016.xlsx | 1/28/2015  | 3/18/2016  | J719         | J 1119     |

Note: Arc_Project_chl_values_July14_Dec14.csv also has data from WaterSamples_From Dahlgren.csv
