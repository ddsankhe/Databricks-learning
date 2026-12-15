# Databricks-learning
# Databricks Data Engineer Interview Prep (30 Mins/Day)

## Progress Tracker

| Day | Topic | File | Confidence (1-3) |
| :--- | :--- | :--- | :---: |
| 01 | Control Plane vs. Compute Plane | `week1-delta-internals/day01_architecture.py` | ⬜ |
| 02 | Delta Lake `_delta_log` & ACID | `week1-delta-internals/day02_delta_log.sql` | ⬜ |
| 03 | Schema Enforcement, Evolution & Time Travel | `week1-delta-internals/day03_schema_timetravel.sql` | ⬜ |
| 04 | Small Files, `OPTIMIZE` & `VACUUM` | `week1-delta-internals/day04_maintenance.sql` | ⬜ |
| 05 | Data Skipping, Z-Order & Liquid Clustering | `week1-delta-internals/day05_liquid_clustering.sql` | ⬜ |
| 06 | Hands-On Delta Drill | `week1-delta-internals/day06_delta_drill.sql` | ⬜ |
| 07 | Week 1 Mock Q&A Review | `week1-delta-internals/day07_review.md` | ⬜ |
| 08 | Medallion Architecture (Bronze/Silver/Gold) | `week2-ingestion-medallion/day08_medallion.md` | ⬜ |
| 09 | `COPY INTO` vs. Auto Loader (`cloudFiles`) | `week2-ingestion-medallion/day09_autoloader.py` | ⬜ |
| 10 | Structured Streaming (`availableNow`, Watermarks) | `week2-ingestion-medallion/day10_streaming.py` | ⬜ |
| 11 | Idempotent Writes (`MERGE INTO`, `replaceWhere`) | `week2-ingestion-medallion/day11_merge_cdc.sql` | ⬜ |
| 12 | Change Data Feed (`table_changes`) | `week2-ingestion-medallion/day12_cdf.sql` | ⬜ |
| 13 | Declarative Pipelines (Lakeflow / DLT Expectations) | `week2-ingestion-medallion/day13_dlt_pipeline.sql` | ⬜ |
| 14 | Hands-On Bronze-to-Silver Drill | `week2-ingestion-medallion/day14_e2e_drill.py` | ⬜ |
| 15 | Spark UI, Stages, Tasks & Query Profile | `week3-spark-tuning/day15_spark_ui.md` | ⬜ |
| 16 | Data Skew Diagnosis & Fixes | `week3-spark-tuning/day16_data_skew.py` | ⬜ |
| 17 | Join Strategies (Broadcast vs. Sort-Merge) | `week3-spark-tuning/day17_joins.py` | ⬜ |
| 18 | Adaptive Query Execution (AQE) | `week3-spark-tuning/day18_aqe.py` | ⬜ |
| 19 | Partitions (`repartition` vs `coalesce`) & Spill | `week3-spark-tuning/day19_partitions_spill.py` | ⬜ |
| 20 | Compute Selection & Photon Acceleration | `week3-spark-tuning/day20_compute_finops.md` | ⬜ |
| 21 | Slow Job Troubleshooting Case Study | `week3-spark-tuning/day21_case_study.md` | ⬜ |
| 22 | Unity Catalog Three-Level Namespace & Grants | `week4-governance-cicd/day22_unity_catalog.sql` | ⬜ |
| 23 | Managed vs. External Tables | `week4-governance-cicd/day23_managed_external.sql` | ⬜ |
| 24 | Row Filters, Column Masks & Lineage | `week4-governance-cicd/day24_security_lineage.sql` | ⬜ |
| 25 | Lakeflow Jobs (Workflows & Triggers) | `week4-governance-cicd/day25_workflows.md` | ⬜ |
| 26 | Git Folders & Databricks Asset Bundles (DABs) | `week4-governance-cicd/day26_dab.yml` | ⬜ |
| 27 | End-to-End System Design Walkthrough | `week4-governance-cicd/day27_system_design.md` | ⬜ |
| 28 | Full 30-Minute Mock Interview | `week4-governance-cicd/day28_mock_interview.md` | ⬜ |
