# Data Engineer Learning Plan
## Lakeflow Connect: Data Ingestion
Built-in connectors inside the platform
- Upload Files. manual. 
- Standard Connectors. S3, kafka. batch/incremental-batch/streaming. 
- Managed Connectors. Saas-apps/databases/APIs. efficient incremental reads/writes. Low code, fully-managed, UI/API, highly efficient. 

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

To include the _metadata column (file name, file modification time), you must explicitly select it in your read query when specifying the source
- `_metadata.file_modification_time`
- `_metadata.file_name`

`_rescued_data` captures mismatched/unparseable fields as JSON during data ingestion, preserving non-conforming input values in your Lakehouse tables, instead of dropping them. 

json-formatted data in a column, can be these types:
- string. less performant. `json_column:key_name_1:key_name_2`
- struct. enforces the json schema, more efficient querying than string. `json_column.key_name_1.key_name_2`
- variant. semi-structured, flexible, best performance. `json_column:key_name_1:key_name_2`

```sql
select schema_of_json('my_json_string');
/* 
get things like:
STRUCT<event_id: BIGINT, tags: ARRAY<STRING>, user: STRUCT<id: STRING, vip: BOOLEAN>>
*/

select from_json(json_col, 'STRUCT<event_id: BIGINT, tags: ARRAY<STRING>, user: STRUCT<id: STRING, vip: BOOLEAN>>') as struct_column from table;

select * from text.`/Volumes/catalog_name/schema_name/volume_name/.../json_folder_name`;

select * -- auto infers schema, turns top-level keys to columns
from read_files(
  '/Volumes/catalog_name/schema_name/volume_name/.../json_folder_name',
  format => 'json' 
)
;

select explode(my_array_col) from my_table;
select parse_json('my_json_string'); -- convert to a variant
```

Data from external sources to Streaming Delta Tables, using serverless compute "Declarative Pipelines":
- The job collects credentials from Unity Catalog.
- The job reaches out to the publicly accessible data source (API, open OLAP port, ...).
- Transforms the data, and stores it to a Streaming Delta Table.

Data from external databases to Streaming Delta Tables:
- The classic compute "Declarative Pipelines" job collects credentials from UC
- Connect and collect data from your Database sources (Ingestion Gateway to for networking)
- The latest state and staging data are saved to your Unity Catalog volume
- A "Serverless Declarative Pipelines" job processes the collected data to your Streaming Delta Tables

Partner Connect. Lets you create trial accounts with select Databricks tech partners, and connect your Databricks workspace to partner solutions from the Databricks UI. Allows you to try partner solutions using your data in Databricks. 

Other ingestion features:
- Lakehouse Federation. query external data sources (mysql, psql, snowflake, etc) without moving data. 
- Zerobus. write event data directly into lakehouse, high throughput, near real-time. 
- Data sharing. share data across platforms/clouds/regions. 

Databricks marketplace. Open exchange for all data products - datasets/notebooks/dashboards/ML models etc. 

## Lakeflow Jobs: Deploy Workloads
Orchestrate workload within Databricks - notebooks, SQL queries, dashboards, pipelines, etc.

Trigger types: manual/scheduled/continuous/file-arrival/table-updates/API. 

A "job" is what get scheduled, and can contain multiple tasks as a DAG. A task can contain a notebook/script/query/dbt/etc, and can depend on other tasks. 

Compute options:
- Interactive clusters. Shared by multiple users, for ad-hoc uses. Can have contention -> performance unpredictable. Not cost efficient, avoid in prod. 
- Job Clusters. Terminate when the job ends, so ~50% cheaper. Subject to start-up times. Can reuse the same cluster across tasks for to save cost. Each job gets dedicated compute resources -> predictable performance. Requires more config/managements than serverless. Cost components includes DBUs, infra cost, ops cost. 
- Serverless. faster cluster, auto-scale, lower cost. Optimal choice for most prod workloads, because of its ops simplicity, perf optimization, reliability, cloud-independence. Cost component is only DBUs - single bill that includes infra and ops cost. 
- SQL warehouses. For sql queries, dashboards/BI. high concurrency, auto-scaling, auto start/stop, adjustable cluster size, max clusters config for peak loads. 

A job can have many tasks, and each can have their own compute resource. 

If a task uses serverless compute, can set mode:
- standard mode: longer startup time, cost-efficient
- performance optimized mode: faster startup time, for time-sensitive workloads

You can set up task/job notifications. 

Task notebook path etc can be from git. 

A job can have a defined max concurrent runs, and so can be queued. 

Job parameters: key-val pairs defined for the job. Applied to all tasks in the job. Can be overridden when triggering. 

Task parameters: key-val pairs defined for the task. Support condition execution, looping, passing context between tasks. Created during execution, ideal for decisions that depend on processing results. `{{job.start_time.day}}`, `{{task.name}}`. 

Job-level parameters override task-level parameters when both define the same key.

Advanced task types:
- Run-if tasks: Control task execution based on the outcomes of upstream tasks. 
  - all succeeded
  - at least one succeeded
  - none failed (some could be skipped)
  - custom combinations
  - ...
- If/Else tasks: allowing branches based on data conditions, processing results, or business rules.
- For Each tasks: the same logic is applied to multiple data partitions/parameters, with optionally parallel nested tasks.

Failed task can be rerun, optionally with different parameters, or logics, with audit trails. 

Job performance monitoring. `system.lakeflow` is a built-in, read-only schema that logs all job activity across workspaces in the region. Contains these tables:
- jobs: Job basic info
- job_tasks: Task basic defs
- job_run_timeline: Each job run over time
- job_task_run_timeline: Each task run over time
- Pipelines: Pipelines basic info

Actionable Insights:
- High Planning Time: need for better partitioning, or metadata optimization
- High Execution Time: opportunities for join optimization, broadcast strategies, or skew handling
- Resource Bottlenecks: memory, CPU, or I/O constraints that require cluster config adjustments

Break complex DAGs into logical business units, rather than technical components. Each module should represent a cohesive business function that can be developed/tested/deployed independently.

Parent jobs orchestrate child jobs, creating clean separation of concerns while maintaining overall workflow coordination.

Child jobs can be reused across multiple parent workflows.

Jobs supports execution of notebooks from Git, can specify repo/brach/tag/auth.

Enable Photon acceleration for faster/cheaper job execution. 

## Apache Spark Declarative Pipelines
Spark declarative pipelines can move data Bronze -> Silver -> Gold, after Lakeflow Connect ingests them. 

The medallion architecture:
- Bronze. The raw data ingestion layer. Data is brought in as-is, sometimes with additional metadata columns.
- Silver. Where cleaning and transformation happen, turning raw data into a more usable/refined table.
- Gold. The final business-level aggregates. For downstream use cases: reporting, machine learning, AI, streaming analytics, etc.

Streaming Tables (ST): Support for streaming/incremental data processing. 
- `create or refresh streaming table ... as select ... from stream read_files();`. 
- `create or refresh streaming table ... as select ... from stream my_upstream_st;`. 

Materialized Views (MV): Records are processed as required, to return accurate results for the current data state. uses serverless compute.  
- `create or refresh materialized view  ... as ...`

Write pipeline code using sql or py files (recommended), or use notebooks. 


## DevOps Essentials for Data Engineering



## Advanced Techniques with Apache Spark Declarative Pipelines



## Databricks Data Privacy



## Databricks Performance Optimization



## Automated Deployment with Declarative Automation Bundles





















