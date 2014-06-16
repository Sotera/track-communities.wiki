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

#### Defining Your Own Data Table ####

The HIVE table SQL file for describing your data is located at:

    /srv/software/aggregate-micro-paths/hive-streaming/etl.sql
    or
    [git repository home]/aggregate-micro-paths/hive-streaming/etl.sql

This should map your data structure similar to as follows:

    drop table my_table;
    create external table my_table
    (
      name string,
      latitude string,
      longitude string,
      time string
    )
    ROW FORMAT DELIMITED
       FIELDS TERMINATED BY ','
    location '/tmp/my_tableone/';

    drop table my_table_final;
    create table my_table_final as
    select trim(name) as name, trim(latitude) as latitude, trim(longitude) as longitude, 
    concat('20', substr(trim(time),1,2), '-', 
           substr(trim(time),3,2), '-', substr(trim(time),5,2),
           ' ', 
          substr(trim(time),7,2),':', substr(trim(time),9,2),':00') as dt
    from my_table;

#### Configuring the Data Loader and Analytic Runner ####

The example configuration file for your data loader and analytic runner is located at: 

    /srv/software/aggregate-micro-paths/hive-streaming/conf/ais.ini
    or
    [git repository home]/aggregate-micro-paths/hive-streaming/conf/ais.ini

The key edits you need to worry about are mapping your table name and field names to the previous step's values:

    [AggregateMicroPath]
    table_name:my_example_final

    table_schema_id: name
    table_schema_dt: dt
    table_schema_lat: latitude
    table_schema_lon: longitude

    # in seconds
    time_filter: 86400
    # in KM
    distance_filter: 1000

    # let's just do the whole world
    lower_left_lat: -90
    lower_left_lon: -180
    upper_right_lat: 90
    upper_right_lon: 180

    trip_name: my_example_final

    # MUST be a factor of 10
    # 0.1 ~= 10KM, 0.01 ~= 1KM, 0.001 ~= 100M...

    resolution_lat: 0.1
    resolution_lon: 0.1
    temporal_split: hour

#### Making Your Own Data File ####

The example executable script to load your data and run the analytics is located at:

    /srv/software/aggregate-micro-paths/hive-streaming/run_ais.sh
    or
    [git repository home]/aggregate-micro-paths/hive-streaming/run_ais.sh

The key edits you need to you need to worry about are mapping the directories to the previous steps' table name values:

	# Prepare data in HDFS and Hive table
	hadoop fs -rm /tmp/ais_smallone/*
	hadoop fs -rmdir /tmp/ais_smallone
	hadoop fs -mkdir /tmp/ais_smallone
	gzip -d aisShipData.csv.gz
	hadoop fs -put aisShipData.csv /tmp/ais_smallone/
	hive -f etl.sql

	# Create output directory, remove old output
	mkdir -p output
	rm -f output/micro_path_ais_results.csv

	# Run Job
	python AggregateMicroPath.py -c ais.ini

	# Get Results
	echo -e "latitude\tlongitude\tcount\tdate" > output/micro_path_ais_results.csv
	hive -S -e "select * from micro_path_intersect_counts_ais_small_final;" >> output/micro_path_ais_results.csv

