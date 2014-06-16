### Example Files ###

**[Aggregate Micro Paths](https://github.com/Sotera/aggregate-micro-paths)** provides the following example files:
* a .csv formatted data file
* a HIVE table SQL file for describing your data,
* a configuration file for your data loader and analytic runner,
* an executable script to load your data and run the analytics

The following sub-sections help describe how you can utilize and customize those files to load your own data into the system.

#### Making Your Own Data File ####

The example .csv formatted file is located at:

    /srv/software/aggregate-micro-paths/hive-streaming/aisShipData.csv
    or
    [git repository home]/aggregate-micro-paths/hive-streaming/aisShipData.csv

Your structure, fields, and format does not need to mirror the given sample file, but must contain the following Key Data Fields: <br/>[ ID, TIMESTAMP, LATITUDE, LONGITUDE ]

    'OCEAN LUCKY',25.20564,120.6755,1203220340
    'FALCON',24.54659,54.24008,1203220339
    ...
    etc.


