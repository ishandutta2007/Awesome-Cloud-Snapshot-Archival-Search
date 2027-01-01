![Awesome Cloud Snapshot & Archival Search Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome Cloud Snapshot & Archival Search

## Top Cloud Snapshot, Cold-Tier Indexing & Object-Storage Archival Search Ecosystem

**Curated List of SaaS Platforms & Open-Source GitHub Projects**  
*Focused on Amazon S3 / GCS / Azure Blob Search, Cold-Tier Indexing, Historical Log Replay, Immutable Snapshot Recovery & Cost-Effective Data Archival*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Cloud Snapshot & Archival Search**. These tools decouple compute from storage to query, index, hydrate, and analyze historical logs, VM/Kubernetes snapshots, backups, and cold datasets stored directly in low-cost cloud object storage (such as Amazon S3, Google Cloud Storage, and Azure Blob Storage) without maintaining expensive hot-tier clusters.



**Examples** include Elastic Searchable Snapshots, ChaosSearch, Cribl Lake, Hydrolix, Snowflake, Veeam Data Cloud, Rubrik, Cohesity, Logz.io, and Sumo Logic (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, S3-backed search engines, serverless Parquet/Iceberg querying, and long-term telemetry storage — ideal for data engineers, security analysts, and SREs building cost-efficient archival search pipelines.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📚 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 🌐 Sector Overview & Market Dynamics

The global cloud data archival, snapshot management, and observability data lake market is estimated at **$18B–$25B+**, driven by explosive telemetry growth and compliance retention mandates. The sector is **moderately fragmented**, split between hyperscale cloud data platforms (Snowflake), enterprise backup/security incumbents (Veeam, Rubrik, Cohesity), and specialized object-storage search innovators (Cribl, Hydrolix, ChaosSearch).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Snowflake](https://snowflake.com)** | Cloud data platform supporting long-term data retention, Time Travel snapshots, external table querying over S3/GCS/Azure, and Iceberg lakehouse search. | `$2.00/credit` (Standard) | 30-day free trial with $400 free usage, no CC required | `$55B+ market cap` (`~$3.6B+ ARR`) |
| **[Veeam Data Cloud](https://veeam.com)** | Cloud-native backup and data management service enabling indexed metadata search, granular recovery, and compliance discovery across archived cloud snapshots. | `$2.63/user/mo` (M365) / `$155/workload/yr` | 30-day free trial (full features); Community Edition free for 10 workloads | `$15B valuation` (`~$1.7B+ ARR`) |
| **[Rubrik](https://rubrik.com)** | Zero-trust data security and cloud backup platform featuring global predictive search across immutable snapshots for rapid file recovery and threat hunting. | `$150/workload/yr est.` (Enterprise) | 30-day guided enterprise trial / PoC via sales | `$9B+ market cap` (`~$900M+ ARR`) |
| **[Elastic Searchable Snapshots](https://elastic.co)** | Mount and directly search historical index snapshots stored in low-cost object storage (S3, GCS, Azure Blob) without full restoration. | `$95/mo` (Standard Hosted) | 14-day free trial, full Elastic Cloud features, no CC required | `$8B+ market cap` (`~$1.4B+ ARR`) |
| **[Cohesity](https://cohesity.com)** | AI-powered data security and management platform providing Google-like global indexing and full-text search across massive backup and archival snapshots. | `$120/TB/mo est.` (DataProtect) | 30-day free trial / guided cloud PoC | `$7B+ valuation` (`~$1.5B+ rev`) |
| **[Cribl Lake](https://cribl.io)** | Turnkey observability data lake that stores telemetry in open formats on object storage with instant search, replay, and zero-schema-lock-in archival. | `$0.02/GB/mo` (BYOS) / `$0.05/GB/mo` (Managed) | Free tier: up to 1 TB/day processing & 50 GB Lake storage | `$3.5B valuation` (`~$200M+ ARR`) |
| **[Sumo Logic](https://sumologic.com)** | Cloud-native log analytics and SIEM platform featuring Infrequent Data Tier and S3 archive ingestion for cost-effective compliance and forensic search. | `$3.14/GB` ingested (Essentials) | 30-day free trial, up to 1 GB/day ingestion, no CC required | `$1.7B valuation` (`~$300M+ rev`) |
| **[Hydrolix](https://hydrolix.io)** | Streaming data lake platform engineered for high-density compression and sub-second interactive search over petabytes of historical log data in object storage. | `$0.20/GB` ingested (BYOC) / `$0.45/GB` (Cloud) | 7-day free trial / AWS Marketplace PoC, no permanent free tier | `$500M+ est. valuation` (`$145M+ raised`) |
| **[Logz.io](https://logz.io)** | Cloud observability platform offering Data Optimization Hub and cold-tier S3 archival with instant rehydration and historical log search capabilities. | `$0.92/GB` ingested (Pro Logs) | Free tier: 1 GB/day log ingestion, 1-day retention (14-day Pro trial) | `$100M+ est. rev` (`$150M+ raised`) |
| **[ChaosSearch](https://chaossearch.io)** | Cloud data lake platform that indexes and transforms customer S3 and GCS object storage into a fully searchable, Elastic-compatible analytics store. | `$1,000/mo est.` (1 TB/day entry) | 14-day guided Proof-of-Value (POV) trial on sample S3/GCS bucket | `$56M raised` (`~$15M est. rev`) |



## 🛠️ Open-Source GitHub Projects

- **[MinIO](https://github.com/minio/minio)** [![GitHub_Stars](https://img.shields.io/github/stars/minio/minio?style=social&color=white)](https://github.com/minio/minio/stargazers)  
  High-performance, S3-compatible open-source object storage server with bucket versioning, object locking, and bucket notifications for self-hosted archival tiers.

- **[Meilisearch](https://github.com/meilisearch/meilisearch)** [![GitHub_Stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers)  
  Fast, developer-friendly open-source search engine supporting automated snapshot creation, S3 backups, and instant full-text search restoration.

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Blazing-fast open-source columnar OLAP database supporting tiered object storage (S3/GCS), zero-copy replication, and compressed historical log analytics.

- **[Restic](https://github.com/restic/restic)** [![GitHub_Stars](https://img.shields.io/github/stars/restic/restic?style=social&color=white)](https://github.com/restic/restic/stargazers)  
  Fast, deduplicated, encrypted backup and snapshot tool supporting S3/B2/Azure with FUSE-based snapshot file browsing.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process open-source analytical SQL engine capable of querying partitioned Parquet, JSON, and Iceberg snapshots directly over HTTP/S3 with predicate pushdown.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, cloud-native open-source log aggregation system engineered to store compressed log chunks and indexes directly in S3, GCS, or MinIO.

- **[Typesense](https://github.com/typesense/typesense)** [![GitHub_Stars](https://img.shields.io/github/stars/typesense/typesense?style=social&color=white)](https://github.com/typesense/typesense/stargazers)  
  Open-source typo-tolerant search engine built in C++ featuring automated snapshot backups for portable archival and rapid disaster recovery.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance observability data pipeline for routing, transforming, and archiving high-volume logs into S3 Parquet buckets for downstream search.

- **[OpenObserve (ZincObserve)](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  High-performance open-source observability and log search platform storing compressed Parquet files directly in S3/MinIO with significantly lower storage costs.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  High-performance open-source real-time analytical database featuring compute-storage separation and direct querying over S3, HDFS, Iceberg, and Parquet archives.

- **[Thanos](https://github.com/thanos-io/thanos)** [![GitHub_Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers)  
  Highly available Prometheus setup with long-term object storage (S3/GCS/Azure) archival and global querying capabilities.

- **[VictoriaLogs (VictoriaMetrics)](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, resource-efficient open-source log database capable of high-ratio compression and rapid full-text search across terabytes of archived telemetry data.

- **[Tantivy](https://github.com/quickwit-oss/tantivy)** [![GitHub_Stars](https://img.shields.io/github/stars/quickwit-oss/tantivy?style=social&color=white)](https://github.com/quickwit-oss/tantivy/stargazers)  
  High-speed open-source full-text search engine library in Rust powering modern cloud-native object-storage search engines like Quickwit.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed open-source SQL query engine engineered to federate and search massive historical datasets archived across S3, Iceberg, Delta Lake, and Hive.

- **[OpenSearch Searchable Snapshots](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Open-source distributed search engine supporting remote-backed storage and searchable snapshots to query archived indices directly from S3-compatible object stores.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  Next-generation open-source MPP analytical database enabling sub-second queries directly on cold object storage data lakes without data migration.

- **[Kopia](https://github.com/kopia/kopia)** [![GitHub_Stars](https://img.shields.io/github/stars/kopia/kopia?style=social&color=white)](https://github.com/kopia/kopia/stargazers)  
  Fast, encrypted open-source backup and snapshot tool supporting content-addressable deduplication and instant snapshot browsing/mounting across cloud object stores.

- **[Velero](https://github.com/vmware-tanzu/velero)** [![GitHub_Stars](https://img.shields.io/github/stars/vmware-tanzu/velero?style=social&color=white)](https://github.com/vmware-tanzu/velero/stargazers)  
  Kubernetes cluster resource and persistent volume snapshot archival tool for backing up and migrating workloads to cloud object storage.

- **[Quickwit](https://github.com/quickwit-oss/quickwit)** [![GitHub_Stars](https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white)](https://github.com/quickwit-oss/quickwit/stargazers)  
  Cloud-native, stateless open-source search engine built in Rust designed to execute sub-second full-text and analytical queries directly on Amazon S3 and object storage.

- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage framework bringing ACID transactions, scalable metadata indexing, and snapshot time-travel queries to cloud data lakes.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open-source table format for huge analytic datasets providing snapshot isolation, time-travel queries, and partition evolution on cloud object storage.

- **[Apache Hudi](https://github.com/apache/hudi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Open-source data lakehouse platform enabling incremental snapshot queries, record-level indexing, and time-travel over cloud object storage.

- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Real-time distributed OLAP datastore supporting tiered storage with deep-store archival in S3/GCS for low-latency analytical queries.

- **[Apache Parquet](https://github.com/apache/parquet-java)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/parquet-java?style=social&color=white)](https://github.com/apache/parquet-java/stargazers)  
  Columnar archival storage format enabling fast column pruning and predicate pushdown during cold object-storage searches.



**Frameworks for building custom systems**: Combine **Vector** (log routing) with **MinIO / AWS S3**, **Apache Iceberg** or **Parquet**, and **Quickwit**, **OpenObserve**, or **DuckDB** for low-cost, infinitely scalable archival search platforms.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Archived snapshots and historical logs often contain PII, credentials, or regulated customer data; ensure encryption at rest (KMS), immutable object locks (WORM), and strict RBAC policies.

- Querying cold object storage directly incurs cloud provider API request (`GET`/`LIST`) and data retrieval fees; use partitioning, Parquet/columnar formats, and local SSD caching to control costs.



---



**Made for data engineers, SREs, security analysts, and open-source developers.**  

Let's make cloud snapshot and archival search more open, fast, and cost-effective.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Snapshot-Archival-Search&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Snapshot-Archival-Search&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Cloud Snapshot & Archival Search**! If you find this curated list helpful, please **star**, **fork**, and **share** the repository with your team and community.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
