Data science works well on a laptop until the data stops fitting on one. At that point, the tools and habits that worked on small datasets (loading a CSV into memory, training a model on one CPU) break down, and the work needs to be spread across many machines.
 
This article explains **distributed computing**: what it is, why it exists, and why it is the foundation of scalable data science. It then walks through the framework that popularised the approach, **Hadoop** (HDFS, MapReduce and YARN), and shows how modern platforms such as Spark, Databricks and Microsoft Fabric build on the same ideas.
 
## Table of Contents
 
1. [Summary](#summary)
2. [Why Distributed Computing Matters for Data Science](#1-why-distributed-computing-matters-for-data-science)
3. [What Makes Data "Big"?](#2-what-makes-data-big)
4. [Why One Machine Is Not Enough](#3-why-one-machine-is-not-enough)
5. [What Distributed Computing Is](#4-what-distributed-computing-is)
6. [Design Considerations](#5-design-considerations-for-distributed-systems)
7. [Anatomy of a Cluster](#6-anatomy-of-a-cluster)
8. [Hadoop Overview](#7-hadoop-overview)
9. [HDFS: Distributed Storage](#8-hdfs-distributed-storage)
10. [MapReduce: Distributed Processing](#9-mapreduce-distributed-processing)
11. [YARN: Resource Management](#10-yarn-resource-management)
12. [How HDFS and MapReduce Work Together](#11-how-hdfs-and-mapreduce-work-together)
13. [The Hadoop Ecosystem](#12-the-hadoop-ecosystem)
14. [Limitations of Hadoop MapReduce](#13-limitations-of-hadoop-mapreduce)
15. [Modern Platforms: Spark, Databricks and Microsoft Fabric](#14-modern-platforms-spark-databricks-and-microsoft-fabric)
16. [Key Takeaways](#key-takeaways)
17. [Glossary](#glossary)
---
 
## Summary
 
After reading this article you will be able to:
 
- Explain why distributed computing is essential for scalable data science.
- Identify the key concepts of distributed systems: clusters, replication, fault tolerance, scalability and transparency.
- Explain **MapReduce** in the context of a specific scenario, including how they work.
- Describe how HDFS stores data and how YARN and MapReduce process it.
- Identify the drawbacks of Hadoop MapReduce and why newer engines replaced it.
- Modify a simple MapReduce example to change what is being computed.
---
 
## 1. Why Distributed Computing Matters for Data Science
 
A typical data science workflow has several stages, and **each one hits a wall as data grows**:
 
| Stage | On a single machine | With distributed computing |
|-------|---------------------|----------------------------|
| **Ingestion and storage** | Data must fit on one disk; one disk failure can lose everything. | Data is split across many machines and replicated, so storage grows by adding nodes. |
| **Cleaning and feature engineering** | Operations run on one CPU and the dataset must fit in memory. | The same transformations run in parallel over partitions of the data. |
| **Exploration and aggregation** | Group-bys and joins on billions of rows run out of memory or take hours. | Aggregations and joins are computed in parallel and combined. |
| **Model training** | Training time grows with data size; large datasets may not load at all. | Training is parallelised across partitions, or hyperparameter searches run concurrently. |
| **Scoring and deployment** | Batch scoring of large datasets is slow. | Scoring is spread across the cluster. |
 
Distributed computing matters for data science because it allows teams to:
 
- **Work with all of the data**, not just a sample that fits in memory. More data often improves model quality, especially for rare events and long-tail behaviour.
- **Cut time to insight.** A job that takes ten hours on one machine can finish in minutes on a cluster of many.
- **Scale predictably.** When data doubles, you add machines instead of redesigning the pipeline.
- **Stay reliable.** Real clusters lose machines regularly, and distributed frameworks are built to carry on regardless.
- **Control cost.** A cluster of commodity or cloud machines is usually cheaper than one very large specialist server, and cloud clusters can be scaled up for a job and shut down afterwards.
The concepts in this article (partitioning data, processing the partitions in parallel, then combining results) are the same ones behind Spark DataFrames, distributed SQL engines and large-scale machine learning.
 
---
 
## 2. What Makes Data "Big"?
 
The "bigness" of data is usually described with four characteristics, known as the **4 Vs**.
 
| V | Meaning | Example |
|---|---------|---------|
| **Volume** | The amount of data stored and processed (terabytes, petabytes and beyond). | Years of video uploads on a streaming platform. |
| **Velocity** | The speed at which data is generated and must be ingested or processed, sometimes in real time. | Millions of posts, clicks or sensor readings per second. |
| **Variety** | The range of formats and structures: structured (tables), semi-structured (JSON, XML, logs) and unstructured (text, images, video). | A social network storing text, photos, videos and relationship graphs. |
| **Veracity** | The accuracy and quality (trustworthiness) of the data. | User-generated content that may be incorrect, duplicated or malicious. |
 
> **Why veracity matters for data science:** an increase in volume often comes with a decrease in quality, especially when ingesting data from external sources you do not control. This is a particular issue for platforms built on user-generated content, such as social media and video-sharing sites. Models trained on poor-quality data produce poor-quality predictions, however much compute you throw at them.
 
### Examples of Big Data by Domain
 
| Domain | Examples of big data |
|--------|----------------------|
| **Social networks** (Twitter/X, Facebook, YouTube) | User-generated content (text, images, video), user interactions, user-to-user relationships |
| **Streaming services** (Netflix, Spotify) | Content categorisations, viewership statistics, engagement metrics |
| **Geographic information systems (GIS)** | Remote sensing imagery, map layers, weather observations |
| **Sensor data** | Point cloud data such as LiDAR |
| **Telecommunications** | Calls, messages and other communication records, network coverage data |
 
Other common domains include e-commerce, finance and medicine.
 
---
 
## 3. Why One Machine Is Not Enough
 
### Practical limits
 
There is a physical limit to how far one machine can be scaled in CPU, memory and storage. The physical size of transistors limits how many cores fit on one CPU and how much memory can be connected to a single machine.
 
Even if those limits could be overcome, a single large machine still suffers from performance bottlenecks and from problems of **scalability**, **reliability** and **cost efficiency**.
 
### The three core components of a computer
 
| Component | Role | Characteristics |
|-----------|------|-----------------|
| **CPU** (Central Processing Unit) | Executes instructions and processes data held in RAM. Modern CPUs have multiple cores that run instructions in parallel. | Fast, limited by core count |
| **RAM** (Random Access Memory) | Temporary storage for data and instructions currently in use. | Much faster read/write than disk; **volatile** (needs power) |
| **SSD** (Solid-State Drive) | Persistent storage for the operating system, software and user data. | Slower than RAM; **non-volatile** (keeps data without power) |
 
Standard interfaces connect the CPU, RAM and SSD. The speed of these interfaces creates **performance bottlenecks**: even the most powerful single machine is held back by how fast data can move between components.
 
### Two ways to scale
 
| Approach | Description | Limitation |
|----------|-------------|------------|
| **Vertical scaling** (scale up) | Buy a bigger machine with more CPU, RAM and disk. | Hard physical ceiling, rapidly rising cost, single point of failure. |
| **Horizontal scaling** (scale out) | Add more machines and share the work. | Needs software that coordinates the machines, which is what distributed computing provides. |
 
---
 
## 4. What Distributed Computing Is
 
**Distributed computing** is the practice of spreading storage and computation across multiple connected machines (nodes) that cooperate to complete a task as if they were one system.
 
Two ideas sit at its core:
 
1. **Distributed storage:** split data into pieces and keep copies on different machines.
2. **Distributed processing:** send the computation to where the pieces live, work on them in parallel, then combine the results.
The same pattern appears throughout data science tooling: *partition the data, process partitions in parallel, aggregate the results*.
 
---
 
## 5. Design Considerations for Distributed Systems
 
| Concept | Question it answers |
|---------|---------------------|
| **Reliability** | What happens when a machine, disk or network link fails? Can the system keep working without losing data? |
| **Scalability** | Can we handle more data or load by adding more machines? |
| **Concurrency** | Can many processes or users read and write at the same time without conflicts? |
| **Heterogeneity** | Can the system run across different hardware, operating systems and networks? |
| **Transparency** | Can users interact with the cluster as if it were a single system, hiding the complexity of distribution? |
| **Cost efficiency** | Can we use affordable commodity hardware instead of expensive specialist machines? |
 
---
 
## 6. Anatomy of a Cluster
 
A **cluster** is a group of connected computers that work together as one system. It can be simplified into three components:
 
- **Master node:** coordinates the cluster, tracks where data is stored and schedules work.
- **Network:** a local area network (LAN) or wide area network (WAN) connecting the nodes.
- **Worker nodes:** store data and perform the actual computation.
```mermaid
flowchart TB
    M["Master Node<br/>(coordination and metadata)"]
    N(("Network<br/>LAN / WAN"))
    W1["Worker Node 1"]
    W2["Worker Node 2"]
    W3["Worker Node 3"]
    M --- N
    N --- W1
    N --- W2
    N --- W3
```
 
---
 
## 7. Hadoop Overview
 
**Apache Hadoop** is an open-source framework for distributed storage and processing of big data on clusters of commodity hardware. It was the first widely adopted implementation of these ideas, and its design still shapes modern tools. It has three core components:
 
| Component | Purpose |
|-----------|---------|
| **HDFS** | Distributed *storage* |
| **MapReduce** | Distributed *processing* |
| **YARN** | Cluster *resource management* |
 
The workflow is: **store** the data in HDFS, then **process** it with MapReduce, with YARN allocating the cluster's resources.
 

<img width="940" height="513" alt="image" src="https://github.com/user-attachments/assets/0faf3721-415d-469d-8561-2d7d754f6f27" />

 
## 8. HDFS: Distributed Storage
 
The **Hadoop Distributed File System (HDFS)** provides the software, metadata storage and management needed to implement scalable distributed storage on a cluster. It is written in Java and runs on any operating system that supports the Java Virtual Machine (JVM).
 
### Blocks and replication
 
- Data is divided into **blocks of a fixed size** (typically **128 MB**) which are distributed across multiple worker nodes.
- Each block is **replicated**, and the replicas are stored on **separate worker nodes**. If one node crashes, the data is still available elsewhere. This makes HDFS **fault tolerant**.
- The **replication factor** depends on the level of reliability or concurrency required. The default is **3**, which is enough for most commercial applications where data is not accessed by more than one or two processes simultaneously.
- The data ends up on the underlying file system of each worker node, while the master node tracks where every block lives so blocks can be retrieved or processed in a coordinated way.
> **Trade-off:** because the block size is fixed, a record (for example, a line of text) can be **split across two blocks**. Section 11 explains how this is handled.
 
```mermaid
flowchart LR
    F["Large file<br/>(e.g. 384 MB)"] --> B1["Block A<br/>128 MB"]
    F --> B2["Block B<br/>128 MB"]
    F --> B3["Block C<br/>128 MB"]
    B1 --> D1["DataNode 1"]
    B1 --> D2["DataNode 2"]
    B1 --> D3["DataNode 3"]
    B2 --> D2
    B2 --> D3
    B2 --> D4["DataNode 4"]
    B3 --> D1
    B3 --> D3
    B3 --> D4
```
 
*Each block is stored on three different DataNodes (replication factor 3).*
 
### HDFS components
 
| Component | Role |
|-----------|------|
| **NameNode** | The master. Stores the **metadata** (file names, directory tree, which blocks make up each file and which DataNodes hold them). Does not store the data itself. |
| **Secondary NameNode** | Performs periodic **checkpoints** by merging the NameNode's edit log into the file-system image. Despite the name, it is *not* a hot standby or automatic failover. |
| **DataNode** | A worker. Stores the actual blocks, serves read/write requests and sends regular heartbeats and block reports to the NameNode. |
 
---
 
## 9. MapReduce: Distributed Processing
 
Once data is stored, it needs to be processed. The traditional approach loads all data onto a single machine, which is slow and inefficient, especially for large volumes and varied data types.
 
**MapReduce** takes a divide-and-conquer approach:
 
1. **Split** the job into small tasks.
2. **Process** each part separately and in parallel on different nodes.
3. **Aggregate** the partial results into the final output.
This improves load balancing and saves a considerable amount of time. The model can compute anything from a simple line count to table operations such as transforming columns, aggregating results or joining tables. The same model underpins distributed relational databases that implement standard SQL, and high-level interfaces for working with data frames in a distributed way.
 
### The MapReduce pipeline
 
```mermaid
flowchart LR
    I[Input] --> S[Split]
    S --> M[Mapper Phase]
    M --> SS[Shuffle and Sort]
    SS --> R[Reduce Phase]
    R --> O[Output]
```
 
| Phase | What happens |
|-------|--------------|
| **Input** | Data is read from HDFS. |
| **Split** | Data is divided into logical *input splits*, each processed by one mapper. |
| **Map** | Each mapper processes its split and emits intermediate **key-value pairs**. |
| **Shuffle and Sort** | Pairs are transferred across the network and grouped so that all values for the same key arrive at the same reducer, sorted by key. |
| **Reduce** | Each reducer aggregates the values for each key and writes the final result. |
 
### Worked example: word count
 
Input (two lines):
 
```
the cat sat
the cat ran
```
 
| Stage | Result |
|-------|--------|
| **Map** (line 1) | `(the,1) (cat,1) (sat,1)` |
| **Map** (line 2) | `(the,1) (cat,1) (ran,1)` |
| **Shuffle and Sort** | `cat → [1,1]`, `ran → [1]`, `sat → [1]`, `the → [1,1]` |
| **Reduce** | `(cat,2) (ran,1) (sat,1) (the,2)` |
 
### A data science view of Map and Reduce
 
| Task | Map step | Reduce step |
|------|----------|-------------|
| Count events per user | Emit `(user_id, 1)` for each event | Sum the counts per user |
| Average rating per product | Emit `(product_id, rating)` | Compute the mean per product |
| Build a feature table | Emit `(entity_id, feature_value)` | Combine values for each entity |
| Join two tables | Emit `(join_key, row)` from both tables | Combine matching rows per key |
 
---
 
## 10. YARN: Resource Management
 
Hadoop jobs run on a cluster with limited **RAM, network bandwidth and CPU**. Many jobs run simultaneously and each needs resources to complete, so something has to allocate them efficiently. That is the job of **YARN** (Yet Another Resource Negotiator).
 
| YARN component | Role |
|----------------|------|
| **ResourceManager** | Cluster-wide authority: accepts job requests and allocates resources. |
| **NodeManager** | Runs on each worker node; launches containers and reports resource usage. |
| **ApplicationMaster** | One per job; negotiates resources and coordinates that job's tasks. |
| **Container** | A bundle of resources (CPU, memory) in which a task runs. |
 
---
 
## 11. How HDFS and MapReduce Work Together
 
MapReduce works with HDFS to:
 
- load blocks **locally** on the worker nodes where they are stored, moving computation to the data rather than data to the computation,
- complete any records that are split across blocks, and
- save intermediate results as they are generated in each phase.
Moving computation to the data is a key scalability idea: sending a small program to the data is far cheaper than sending terabytes across the network.
 
### Blocks (physical)
 
A dataset in HDFS is divided into fixed-size blocks distributed across worker nodes, each replicated on separate nodes. To process the whole dataset, one replica of each block is loaded locally on the node that stores it. However, records can still be split across block boundaries.
 
### Input splits (logical)
 
HDFS and MapReduce resolve this by converting physical splits into **logical splits of complete records**, which can then be mapped locally on each worker node.
 
| | Block | Input split |
|---|-------|-------------|
| **Nature** | Physical division of the file | Logical division of the data |
| **Boundaries** | Fixed size, may cut records in half | Aligned to whole records |
| **Used by** | HDFS (storage) | MapReduce (processing) |
 
---
 
## 12. The Hadoop Ecosystem
 
Beyond the three core components, Hadoop has a wider ecosystem of tools for managing, processing and analysing data. These work together for big data management.
 
| Tool | Purpose |
|------|---------|
| **Hive** | SQL-like queries over data in HDFS |
| **Pig** | High-level scripting for data transformation |
| **Apache Spark** | Fast, in-memory distributed processing |
| **Flume** | Collecting and moving large volumes of log data into HDFS |
 
---
 
## 13. Limitations of Hadoop MapReduce
 
Hadoop MapReduce was groundbreaking, but it has well-known drawbacks, especially for data science workloads:
 
- **Heavy disk I/O.** Intermediate results are written to disk between phases, which makes jobs slow.
- **Poor fit for iterative workloads.** Machine learning and graph algorithms repeat passes over the same data, and MapReduce re-reads from disk each time.
- **High latency.** It is designed for batch processing and is not suited to real-time or interactive exploration.
- **Verbose programming model.** Even simple jobs need a lot of boilerplate code, and every problem must be expressed as map and reduce steps.
- **Small files problem.** The NameNode keeps all metadata in memory, so millions of tiny files strain it.
- **Operational complexity.** Setting up, tuning and maintaining a cluster is hard.
- **Single point of failure.** In a basic setup the NameNode is a single point of failure (mitigated with HDFS High Availability).
These limits are why in-memory engines like Spark, with DataFrame and machine learning APIs, became the standard for scalable data science.
 
---
 
## 14. Modern Platforms: Spark, Databricks and Microsoft Fabric
 
Think of Hadoop plus raw Spark as a **do-it-yourself kitchen**: you build the shelves (HDFS), buy the blenders (Spark) and wire everything up yourself. Databricks and Microsoft Fabric are the cloud-managed, "restaurant" versions of that kitchen, which let data scientists focus on the data instead of the infrastructure.

<img width="940" height="513" alt="image" src="https://github.com/user-attachments/assets/0025f756-5e87-476d-b9ea-3da86710876e" />

<img width="940" height="513" alt="image" src="https://github.com/user-attachments/assets/5aa70f2d-7379-413a-8f8b-3762fa5cd8f8" />
 
### Databricks: the professional chef's kitchen
 
Databricks was created by the engineers who originally built Apache Spark, with the aim of giving Spark maximum power in a managed cloud platform.
 
- **Storage: Delta Lake.** Instead of HDFS, data is stored in cloud storage managed by Delta Lake, which tracks changes automatically and provides reliability guarantees (ACID transactions) that protect against data corruption.
- **Engine: Photon.** Databricks offers Photon, a proprietary, vectorised query engine that runs the same workloads (such as SQL and DataFrame operations) significantly faster than standard open-source Spark.
- **Audience:** data engineers and AI/ML practitioners who want fine-grained control over compute and performance.
### Microsoft Fabric: the all-in-one food court
 
Fabric is Microsoft's unified analytics platform. The kitchen, the dining room and the checkout counter are integrated into one product.
 
- **Storage: OneLake.** A single logical data lake for the whole organisation, often described as "OneDrive for data". All workloads share the same data, so there is no need to copy it between services.
- **Engine: managed Spark.** Spark is built in and configured automatically, so there are few settings to manage.
- **Reporting: Power BI.** Power BI is integrated directly, so changes to the data show up in dashboards quickly.
- **Audience:** data analysts and business teams who want a simple workspace without managing infrastructure.
### Comparison
 
| Feature | Hadoop + Spark (DIY) | Databricks | Microsoft Fabric |
|---------|----------------------|------------|------------------|
| **Analogy** | Build-it-yourself kitchen | Professional chef's kitchen | Modern food court |
| **Storage** | HDFS | Delta Lake on cloud storage | OneLake |
| **Engine** | Apache Spark | Optimised Spark with Photon | Managed Spark |
| **Complexity** | High: you build and maintain everything | Medium: you tune the compute, they manage the machines | Low: fully managed SaaS |
| **Best for** | Legacy and on-premises systems | Large-scale data engineering and AI/ML | Microsoft-centric teams wanting fast reporting |
 
### Mapping the analogy to Hadoop concepts
 
| Kitchen analogy | Technology |
|-----------------|------------|
| Pantry shelves | HDFS / Delta Lake / OneLake |
| Chefs preparing parts of the meal in parallel | MapReduce tasks |
| Kitchen manager assigning stations | YARN |
| Blender | Apache Spark |
 
---
 
## Key Takeaways
 
- Scalable data science depends on distributed computing: when data outgrows one machine, storage and processing must be spread across a cluster.
- Big data is characterised by the **4 Vs**: Volume, Velocity, Variety and Veracity.
- A single machine hits physical and performance limits, so we **scale horizontally** with clusters.
- Distributed systems must balance **reliability, scalability, concurrency, heterogeneity and transparency**.
- **HDFS** stores data as replicated, fixed-size blocks across DataNodes, with the NameNode tracking metadata.
- **MapReduce** processes data in parallel: *Input → Split → Map → Shuffle and Sort → Reduce*.
- **YARN** allocates cluster resources among competing jobs.
- MapReduce's disk-heavy, batch-oriented design motivated **Spark** and managed platforms such as **Databricks** and **Microsoft Fabric**, which make distributed computing accessible for everyday data science.
---
 
## Glossary
 
| Term | Definition |
|------|------------|
| **Block** | Fixed-size chunk of a file stored in HDFS (typically 128 MB). |
| **Cluster** | A group of connected computers working together as one system. |
| **DataNode** | HDFS worker node that stores data blocks. |
| **Fault tolerance** | The ability to keep working correctly when components fail. |
| **Horizontal scaling** | Adding more machines to increase capacity. |
| **Input split** | Logical chunk of complete records processed by a single mapper. |
| **Key-value pair** | The basic data unit passed between MapReduce phases. |
| **NameNode** | HDFS master node that stores file-system metadata. |
| **Replication factor** | Number of copies of each block stored in HDFS. |
| **Shuffle and Sort** | Phase that groups and orders mapper output by key for the reducers. |
| **Vertical scaling** | Making a single machine more powerful. |
| **YARN** | Hadoop's cluster resource manager. |