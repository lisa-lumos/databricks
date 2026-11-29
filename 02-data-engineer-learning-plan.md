# Data Engineer Learning Plan
## Data Ingestion with Lakeflow Connect
Built-in connectors inside the platform
- Upload Files. manual. 
- Standard Connectors. S3, kafka. batch/incremental-batch/streaming. 
- Managed Connectors. Saas-apps/databases. efficient incremental reads/writes. 

Ingestion methods:
- batch ingestion: all data is re-ingested each run. 
- incremental batch ingestion: only new data in ingested. 
- streaming ingestion. continuous loads as data is generated. near real-time. micro-batch. 

Delta Lake. Open source protocol, read/write files to cloud storage as UC tables. 

UC tables store data as parquet files, in a folder directory. 
- acid transactions
- dml
- time travel
- schema evolution/enforcement
- ...

Delta Lake loads json logs (track transactions, table versions) along the files. 

Medallion architecture: ingest -> data processing/transformation (bronze, silver, gold) -> consumers. 

Catalog -> schema -> tables/views/volumes...

```sql
describe schema extended my_schema; -- show owner, etc
describe table extended my_table; -- show owner, columns, created time, row count, location (s3://... if aws), table type (managed/external)  etc
describe volume my_catalog.my_schema.my_volume; -- show owner, location, etc
list '/Volumes/catalog_name/schema_name/volume_name/.../folder_name'; -- list files in a folder
select current_catalog(), current_schema();
```

Lakeflow Connect Standard Connectors. S3 (csv/json/parquet/xml/txt/binaryfile/avro/orc) -> Delta tables:
- batch. `create table as select * from read_fils(...)`. can detect file format itself, infer schema. For one-time, ad-hoc ingestion. Can be scheduled though. 
- incremental batch. `create table my_table; copy into my_table from ...;`. subsequent runs of the `copy into` skip already-loaded files. Ideal for thousands of files. 
- incremental batch, or streaming. auto loader. `create or refresh streaming table my_catalog.my_schema.my_table schedule every 1 hour as select * from stream read_files(...)`. Works for both Kafka and S3. Automatically generates a pipeline for it. Compute is backed by serverless spark declarative pipelines. Scales to millions+ of files per hr, backfills with billions of files. 

```sql
select * from parquet.`/Volumes/catalog_name/schema_name/volume_name/.../folder_name`;
select * 
from read_files(
  '/Volumes/catalog_name/schema_name/volume_name/.../folder_name',
  format => 'parquet' 
)
;
copy into my_table
from '/Volumes/catalog_name/schema_name/volume_name/.../folder_name'
fileformat = parquet
copy_options ('mergeSchema' = 'true') -- if files have more cols, add these cols to target table. Schema evolution
;
```

managed tables: default, stored inside databricks. 

external tables: databricks only manage the table's metadata. Supports multiple formats such as Delta Lake. Good for sharing data across platforms, using existing external data. 








## Deploy Workloads with Lakeflow Jobs



## Build Data Pipelines with Apache Spark Declarative Pipelines



## DevOps Essentials for Data Engineering



## Advanced Techniques with Apache Spark Declarative Pipelines



## Databricks Data Privacy



## Databricks Performance Optimization



## Automated Deployment with Declarative Automation Bundles





















