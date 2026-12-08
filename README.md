# Hi, I'm Harshavardhan Reddy 👋
**Senior Data Engineer | Distributed Spark, Streaming & Dimensional Modeling**

With 11+ years of experience designing cloud data platforms across AWS and Azure, I specialize in turning high-volume raw telemetry and transactional logs into low-latency, governed analytical products.

### 🎯 Core Engineering Focus
* **High-Throughput Streaming:** Apache Kafka, Spark Structured Streaming, CDC, and late-arriving event deduplication.
* **Distributed Compute & Lakehouse:** PySpark optimization (AQE, skew mitigation, broadcast joins), Delta Lake, and Medallion Architecture.
* **Product & Enterprise Analytics:** Kimball dimensional modeling (Star Schemas, SCD Type 1/2), dbt, and governed semantic layers.
* **Production Reliability:** Automated data quality gates, metadata-driven orchestration (Airflow), and CI/CD.

### 📊 Proven Production Impact
* **35% faster analytical queries** & **40% lower pipeline runtime** via Medallion Lakehouse standardization across 50+ analytics initiatives.
* **99.2% pipeline reliability** & **60% faster root-cause analysis** through automated PySpark observability and anomaly detection.

### 📌 Featured Architecture Repositories

| Repository | Architecture & Problem Solved | Tech Stack |
| :--- | :--- | :--- |
| **[`dimensional-product-warehouse`](https://github.com)** | Kimball Star Schema & SCD Type 2 engine handling late-arriving facts, cumulative user activity arrays (DAU/WAU/MAU), and automated data quality gates. | `PySpark` · `Delta Lake` · `SQL` · `Airflow` |
| **[`streaming-telemetry-lakehouse`](https://github.com)** | Minutes-latency Kafka → Spark Structured Streaming pipeline with watermarked deduplication and small-file compaction. | `Kafka` · `PySpark` · `Delta Lake` · `Docker` |
| **[`metadata-driven-ingestion-engine`](https://github.com)** | Config-driven incremental ELT framework supporting dynamic watermarks, schema evolution, and Write-Audit-Publish (WAP) quality checks. | `Python` · `PySpark` · `GitHub Actions` |
