## Motivation

Before getting into the technical notes, the human motivation and rationale for this step should be clear, so we begin with a Socratic question: What makes this exciting to researchers? I believe an answer that applies to this project (and that would apply to many other things) is: the idea of _possibility_. And for this project, we show researchers two types of possibilities. First is the possibility in old published data that we have put together in a bigger picture. But it is the second possibility, mentioned in the last sentence of the project abstract, that may be the more compelling one: "Beyond the effort of harmonizing previously published data, [the app] can also evolve and scale for future nPOD data." That possibility for future data is likely several times more exciting to researchers than what we've already done. Unfortunately, this is a difficult problem. Here we have a specification that necessitates evaluation of new database and data handling solutions for the challenge of scale. 

## Technical Notes

### Most Common Databases

#### Benchmarks

At the current stage, data is small enough that everything can be handled in-memory (data.table was built to handle 100GB data if one has that much memory). However, a time will come when not everything can be loaded into memory (though that's not the only reason why a new solution is needed). If we are really serious about future data, we need to look at some benchmarks of different options.  

Source: https://github.com/szilard/benchm-databases/

(times in seconds)

|  Type      | System                              |  Load/Read    |   Aggregation  |   Join   |
| ---------- | ----------------------------------- | ------------- | -------------- | -------- |
|  Stats     | [R DT](1a-R-datatable.txt)          |   30          |       5.5      |    6.5   |
|  Stats     | [R DT key](1a-R-datatable.txt)      |   35          |       1.3      |    1.7   |
|  Stats     | [R dplyr](1b-R-dplyr.txt)           |   30          |       45       |    40    |
|  Stats     | [Py pandas](1c-python-pandas.txt)   |   30          |       8        |    25    |
|  DB        | [MySQL MyISAM](2a-mysql.txt)        |   40          |       45       |    470   |  
|  DB        | [MySQL InnoDB](2a-mysql.txt)        |   430         |       70       |    140   |
|  DB        | [PostgreSQL](2b-postgres.txt)       |   120         |       175      |    55    |
|  MPP       | MPP-1                               |   70          |       0.5      |    2.5   |
|  MPP       | MPP-2                               |   130         |       9        |    4     |
|  MPP       | MPP-3                               |   130         |       6.5      |    15    |
|  MPP       | MPP-4                               |   102         |       7.1      |    8.5   |
|  MPP       | MonetDB                             |   70          |       7        |    1.5   |
|  Big Data  | [Hive](3a-hive.txt)                 |   20          |       250      |    80    |
|  Big Data  | [Impala](3b-impala.txt)             |   20          |       25       |    15    |
|  Big Data  | [Spark](3c-spark.txt)               |   20          |       120      |    130   |
|  Big Data  | [Spark cached](3c-spark.txt)        |   50          |       90       |    17    |
|  GPU       | [MapD](4-mapd.txt)                  |   12          |       0.5      |    0.07  |

#### Integrations Available

The options might be limited to available integration with R given that the front-end and analysis code is R. Fortunately, we're not really limited at all. Comprehensive list of database connection capabilities: https://db.rstudio.com/databases

### Compare and Contrast

#### Ours

The data and metadata have a relational model partially diagrammed below (this doesn't include the tables for the actual data). Data could be in a portable format bundled with the application code either in a [SQLite db](https://www.sqlite.org/about.html) or a collection of `data.tables` in compressed .rda format. 

![old model](https://i.ibb.co/2MVZdmK/relational.png)

#### Others (Role Models)

##### Graph DB

Source: [Use of Graph Database for the Integration of Heterogeneous Biological Data](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5389944/)

Notes: The above example uses Neo4j and imported known relationships from other databases like BioGRID, GWAS Catalog, etc. It's not quite what would work for our use case, because while there are _some_ relationships that would be very suitably represented in graph form (like ontology and other metadata), it seems a little confusing for the other analytical queries required.

##### Hbase
Source:  [A late-binding, distributed, NoSQL warehouse for integrating patient data from clinical trials](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6409386/)

Notes: Our problem is arguably just as hard or harder than the one described because the input data are more unknown and complex. Here some unstructured but known data sources are harmonized and mapped (with the help of a mapping GUI) to records that can be inserted into HBase. Different front-end applications can connect to and query/analyze the data. 

![](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6409386/bin/baz032f2.jpg)


## New Implementation Evaluation

### 1. Graph Databases
Considered Neo4j and Amazon Neptune, but decided it wouldn't quite make sense, so we're really just going to consider the following two options.

### 2. Wide Column Store DBs (Hbase, Cassandra, Google BigTable)

Suitability:
* We have sparse data suitable for wide column stores.
* Columns can be added any time for new/new types of data without painful schema changes.
* Columns can store nested data.
* Timestamp allows data versioning -- sounds like it would be useful.
* Hbase modeled after BigTable, and BigTable largely inter-operable with HBase, so works with common big data ecosystems tools.

![](https://dzone.com/storage/temp/10728428-screen-shot-2018-11-20-at-50524-pm.png) 

#### Schema notes for BigTable

**Row keys**

These row keys are based on docs here: https://cloud.google.com/bigtable/docs/schema-design.

So far we have something along the lines of `CaseID#Source#Feature` because the most common queries would be for data by nPOD case ID. 

Example:
`6045#PMID2233344#beta.count`

**Columns**

Column families

Column families group related columns and can be optional. In our use case we have two column families: **d** (for data), **m** (for metadata. Column families are designated with single letters to keep it short as recommended in schema design (<https://hbase.apache.org/book.html#keysize.cf>). 

Example:

|  d:Value | m:CellTissue | m:CellTissueContext | m:Tags |  
| -------- | ------------ | --------------------| ------ |

(In actuality, there are over 20 metadata columns.)

### 3. BigQuery (Data warehousing)
* Actually just a wide column store (BigTable) under the hood, but has SQL interface and so we can continue using a familiar model.
* Serverless and ~likely~ definitely cheaper.
* Latency in seconds while latency for BigTable in milliseconds.

### Cost considerations
* BigTable billing based on nodes, storage, and egress. For current use case, costs for storage and egress would be negligible. However, costs for development nodes = $0.65/hr * 24 hr * 30 days = $468. Source: https://cloud.google.com/bigtable/pricing
* BigQuery is based on storage and query; because it is serverless, do not need to provision always-on nodes. The free tier includes first 10 GB free each month and first 1 TB per month free for on-demand queries (the option we would use, since it makes more sense than flat-rate). This means everything would be free for a year at least. 

### Gains

Bold indicates gains with either option, non-bold applies to BigTable-like solutions only.

* **Addresses scalability - for much bigger data.**
* Addresses scalability - for unstructured data. (?)
* **Separating data access from the application (separation of concerns) truly allows others to build upon the data -- in fact, want others to be interested in extending or improving upon the current visualization/analysis features.** See: <https://rise.cs.berkeley.edu/blog/exploratory-data-analysis-of-genomic-datasets-using-adam-and-mango-with-apache-spark-on-amazon-emr-aws-big-data-blog-repost/>
* **Allows others to contribute data instantly.**
* Integrates with Apache Hadoop and Spark ecosystem, allowing those with the expertise to submit big data analyses.

### Pains (work required)

Bold indicates pains with either option, non-bold applies to BigTable-like solutions only.

* **Schema design**
* De-normalize data. Separate tables which hold actual data, metadata, and methods data (another type of metadata) will have to be restructured like outlined below.
* **Set up the cloud service.**
* **Scripts for importing data into cloud database.**
* **Figuring out client APIs for getting data out of cloud solution.**
* **Figuring out client APIs for getting data into cloud solution (for when researchers contribute data).**

