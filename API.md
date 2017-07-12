Current API can be retrieved via the /capabilities endpoint on a running NEXUS instance.

```
[
    {
        "path": "/capabilities",
        "name": "Capabilities",
        "parameters": {},
        "description": "Lists the current capabilities of this Nexus system"
    },
    {
        "path": "/correlationMap",
        "name": "Correlation Map",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a correlation map between two datasets given an arbitrary geographical area and time range"
    },
    {
        "path": "/dailydifferenceaverage",
        "name": "Daily Difference Average",
        "parameters": {
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds2": {
                "type": "string",
                "name": "Dataset 2",
                "description": "The second Dataset shortname to use in calculation"
            },
            "ds1": {
                "type": "string",
                "name": "Dataset 1",
                "description": "The first Dataset shortname to use in calculation"
            }
        },
        "description": "Subtracts data in box in Dataset 1 from Dataset 2, then averages the difference per day."
    },
    {
        "path": "/datainbounds",
        "name": "Data In-Bounds Search",
        "parameters": {
            "b": {
                "type": "comma-delimited float",
                "name": "Bounding box",
                "description": "Minimum (Western) Longitude, Minimum (Southern) Latitude, Maximum (Eastern) Longitude, Maximum (Northern) Latitude. Required"
            },
            "parameter": {
                "type": "string",
                "name": "Parameter",
                "description": "The parameter of interest. One of 'sst', 'sss', 'wind'. Required"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "The Dataset shortname to use in calculation. Required"
            },
            "startTime": {
                "type": "string",
                "name": "Start Time",
                "description": "Starting time in format YYYY-MM-DDTHH:mm:ssZ or seconds since EPOCH. Required"
            },
            "endTime": {
                "type": "string",
                "name": "End Time",
                "description": "Ending time in format YYYY-MM-DDTHH:mm:ssZ or seconds since EPOCH. Required"
            }
        },
        "description": "Fetches point values for a given dataset and geographical area"
    },
    {
        "path": "/list",
        "name": "Dataset List",
        "parameters": {},
        "description": "Lists datasets currently available for analysis"
    },
    {
        "path": "/delay",
        "name": "Delay",
        "parameters": {},
        "description": "Waits a little while"
    },
    {
        "path": "/makeerror",
        "name": "MakeError",
        "parameters": {},
        "description": "Causes an error"
    },
    {
        "path": "/heartbeat",
        "name": "Backend Services Status",
        "parameters": {},
        "description": "Returns health status of Nexus backend services"
    },
    {
        "path": "/latitudeTimeHofMoeller",
        "name": "Latitude/Time HofMoeller",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a latitude/time HofMoeller plot given an arbitrary geographical area and time range"
    },
    {
        "path": "/longitudeTimeHofMoeller",
        "name": "Longitude/Time HofMoeller",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a longitude/time HofMoeller plot given an arbitrary geographical area and time range"
    },
    {
        "path": "/longitudeLatitudeMap",
        "name": "Longitude/Latitude Time Average Map",
        "parameters": {
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "startTime": {
                "type": "string",
                "name": "Start Time",
                "description": "Starting time in format YYYY-MM-DDTHH:mm:ssZ or seconds since epoch (Jan 1st, 1970)"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "endTime": {
                "type": "string",
                "name": "End Time",
                "description": "Ending time in format YYYY-MM-DDTHH:mm:ssZ or seconds since epoch (Jan 1st, 1970)"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a Latitude/Longitude Time Average plot given an arbitrary geographical area and time range"
    },
    {
        "path": "/stats",
        "name": "Time Series",
        "parameters": {
            "lowPassFilter": {
                "type": "boolean",
                "name": "Compute Low Pass Filter",
                "description": "Flag used to specify if a low pass filter should be computed during Time Series computation. Optional (Default: True)"
            },
            "b": {
                "type": "comma-delimited float",
                "name": "Bounding box",
                "description": "Minimum (Western) Longitude, Minimum (Southern) Latitude, Maximum (Eastern) Longitude, Maximum (Northern) Latitude. Required"
            },
            "seasonalFilter": {
                "type": "boolean",
                "name": "Compute Seasonal Cycle Filter",
                "description": "Flag used to specify if the seasonal averages should be computed during Time Series computation. Optional (Default: True)"
            },
            "startTime": {
                "type": "string",
                "name": "Start Time",
                "description": "Starting time in format YYYY-MM-DDTHH:mm:ssZ or seconds since EPOCH. Required"
            },
            "endTime": {
                "type": "string",
                "name": "End Time",
                "description": "Ending time in format YYYY-MM-DDTHH:mm:ssZ or seconds since EPOCH. Required"
            },
            "ds": {
                "type": "comma-delimited string",
                "name": "Dataset",
                "description": "The dataset(s) Used to generate the Time Series. Required"
            }
        },
        "description": "Computes a time series plot between one or more datasets given an arbitrary geographical area and time range"
    },
    {
        "path": "/statsSolr",
        "name": "Time Series Solr",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a time series plot between one or more datasets given an arbitrary geographical area and time range"
    },
    {
        "path": "/standardDeviation",
        "name": "Standard Deviation Search",
        "parameters": {
            "allInTile": {
                "type": "boolean",
                "name": "Get all Standard Deviations in Tile",
                "description": "Optional True/False flag. If true, return the standard deviations for every pixel in the tile that contains the searched lon/lat point. If false, return the standard deviation only for the searched lon/lat point. Default: True"
            },
            "longitude": {
                "type": "float",
                "name": "Longitude",
                "description": "Longitude in degrees from -180 to 180. Required."
            },
            "day": {
                "type": "int",
                "name": "Day of Year",
                "description": "Day of year to search from 0 to 365. One of day or date are required but not both."
            },
            "date": {
                "type": "string",
                "name": "Date",
                "description": "Datetime in format YYYY-MM-DDTHH:mm:ssZ or seconds since epoch (Jan 1st, 1970). One of day or date are required but not both."
            },
            "latitude": {
                "type": "float",
                "name": "Latitude",
                "description": "Latitude in degrees from -90 to 90. Required."
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames. Required."
            }
        },
        "description": "Retrieves the pixel standard deviation if it exists for a given longitude and latitude"
    },
    {
        "path": "/corrMapSpark",
        "name": "Correlation Map Spark",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a correlation map between two datasets given an arbitrary geographical area and time range"
    },
    {
        "path": "/timeAvgMapSpark",
        "name": "Time Average Map Spark",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a Latitude/Longitude Time Average plot given an arbitrary geographical area and time range"
    },
    {
        "path": "/timeSeriesSpark",
        "name": "Time Series Spark",
        "parameters": {
            "lowPassFilter": {
                "type": "boolean",
                "name": "Compute Low Pass Filter",
                "description": "Flag used to specify if a low pass filter should be computed during Time Series computation. Optional (Default: True)"
            },
            "b": {
                "type": "comma-delimited float",
                "name": "Bounding box",
                "description": "Minimum (Western) Longitude, Minimum (Southern) Latitude, Maximum (Eastern) Longitude, Maximum (Northern) Latitude. Required"
            },
            "seasonalFilter": {
                "type": "boolean",
                "name": "Compute Seasonal Cycle Filter",
                "description": "Flag used to specify if the seasonal averages should be computed during Time Series computation. Optional (Default: True)"
            },
            "startTime": {
                "type": "string",
                "name": "Start Time",
                "description": "Starting time in format YYYY-MM-DDTHH:mm:ssZ or seconds since EPOCH. Required"
            },
            "spark": {
                "type": "comma-delimited value",
                "name": "Spark Configuration",
                "description": "Configuration used to launch in the Spark cluster. Value should be 3 elements separated by commas. 1) Spark Master 2) Number of Spark Executors 3) Number of Spark Partitions. Only Number of Spark Partitions is used by this function. Optional (Default: local,1,1)"
            },
            "endTime": {
                "type": "string",
                "name": "End Time",
                "description": "Ending time in format YYYY-MM-DDTHH:mm:ssZ or seconds since EPOCH. Required"
            },
            "ds": {
                "type": "comma-delimited string",
                "name": "Dataset",
                "description": "The dataset(s) Used to generate the Time Series. Required"
            }
        },
        "description": "Computes a time series plot between one or more datasets given an arbitrary geographical area and time range"
    },
    {
        "path": "/climMapSpark",
        "name": "Climatology Map Spark",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a Latitude/Longitude Time Average map for a given month given an arbitrary geographical area and year range"
    },
    {
        "path": "/dailydifferenceaverage_spark",
        "name": "Daily Difference Average Spark",
        "parameters": {
            "endTime": {
                "type": "string",
                "name": "End Time",
                "description": "Ending time in format YYYY-MM-DDTHH:mm:ssZ"
            },
            "climatology": {
                "type": "string",
                "name": "Climatology",
                "description": "The Climatology shortname to use in calculation"
            },
            "b": {
                "type": "comma-delimited float",
                "name": "Bounding box",
                "description": "Minimum (Western) Longitude, Minimum (Southern) Latitude, Maximum (Eastern) Longitude, Maximum (Northern) Latitude"
            },
            "startTime": {
                "type": "string",
                "name": "Start Time",
                "description": "Starting time in format YYYY-MM-DDTHH:mm:ssZ"
            },
            "dataset": {
                "type": "string",
                "name": "Dataset",
                "description": "The Dataset shortname to use in calculation"
            }
        },
        "description": "Subtracts data in box in Dataset 1 from Dataset 2, then averages the difference per day."
    },
    {
        "path": "/latitudeTimeHofMoellerSpark",
        "name": "Latitude/Time HofMoeller Spark",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a latitude/time HofMoeller plot given an arbitrary geographical area and time range"
    },
    {
        "path": "/longitudeTimeHofMoellerSpark",
        "name": "Longitude/Time HofMoeller Spark",
        "parameters": {
            "seasonalFilter": {
                "type": "boolean",
                "name": "Apply Seasonal Filter",
                "description": "Specified whether to apply a seasonal cycle filter on the analytics results"
            },
            "minLat": {
                "type": "float",
                "name": "Minimum Latitude",
                "description": "Minimum (Southern) bounding box Latitude"
            },
            "lowPassFilter": {
                "type": "boolean",
                "name": "Apply Low Pass Filter",
                "description": "Specifies whether to apply a low pass filter on the analytics results"
            },
            "maxLon": {
                "type": "float",
                "name": "Maximum Longitude",
                "description": "Maximum (Eastern) bounding box Longitude"
            },
            "minLon": {
                "type": "float",
                "name": "Minimum Longitude",
                "description": "Minimum (Western) bounding box Longitude"
            },
            "startTime": {
                "type": "long integer",
                "name": "Start Time",
                "description": "Starting time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "maxLat": {
                "type": "float",
                "name": "Maximum Latitude",
                "description": "Maximum (Northern) bounding box Latitude"
            },
            "res": {
                "type": "float",
                "name": "Resolution",
                "description": "The resolution of the resulting correlation map"
            },
            "endTime": {
                "type": "long integer",
                "name": "End Time",
                "description": "Ending time in milliseconds since midnight Jan. 1st, 1970 UTC"
            },
            "ds": {
                "type": "string",
                "name": "Dataset",
                "description": "One or more comma-separated dataset shortnames"
            }
        },
        "description": "Computes a longitude/time HofMoeller plot given an arbitrary geographical area and time range"
    }
]
```