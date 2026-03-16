---
tags:
  - Data-Engineering-Design-Patterns
---
 ----
Data engineering systems are rarely data generators. More often, their first stage is data acquisition from various data producers.

###### Two common data loading scenarios: 
1. the full and incremental loads that you’ll use to acquire all or part of the dataset, respectively. 
2. A special type of data ingestion called data replication. 
You’ll see there two other patterns to copy the data without and with transformation that may help you address data privacy issues.

### Full Load
The full load design pattern refers to the data ingestion scenario that works on a complete dataset each time.
It can be useful in many situations, including a database boot-strap or a reference dataset generation.

- The full Loader's implementations will often be batch jobs running on some regular schedule.
- A more dynamically evolving dataset can lead to some issues if use static compute resources to process it.
	 ex. if the dataset doubles in size in one day, the ingestion process will be slower and can even fail due to static hardware limitations.
	- To reduce this data variability impact on your data loading process, you can leverage the auto-scaling capabilities of your data processing layer.
![[Figure 2-1.png]]Shows how to perform a switch between two technical tables and keep the data available.

##### Not Only Ingestion
Although this chapter discusses data ingestion, remember that all the patterns presented here directly impact data analytics and data science workloads, as they load the data into the system.

###### Example 2-2. Extract load implementation with Apache Spark and Delta Lake
---
```
input_data = spark.read.schema(input_data_schema).json("s3://devices/list")

input_data.write.format("delta").save("s3://master/devices")
```
###### Example 2-3. Loading data to a versioned table
---
```
COPY devices_${version} FROM '/data_to_load/dataset.csv' CSV DELIMITER ';' HEADER;
```

###### Example 2-4. Exposing one versioned table publicly
---
```
CREATE OR REPLACE VIEW devices AS SELECT * FROM devices_${version}
```