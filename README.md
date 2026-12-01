🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Erick Guarnizo

**Data engineering skills · Python, SQL, PostgreSQL, dbt**

Ecuador · Open to entry-level data engineering roles, remote or in the US/Canada · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)

I don't have a Data Engineer job title yet; my work experience so far is a 4-month IT support internship at Ecuador's
customs service (SENAE, June–September 2025). What I have is a public portfolio of data pipelines that I designed,
built, tested and documented myself, and one of them runs on a schedule in the cloud. Every number on this page
links to the file or CI run that produced it, so you can check it instead of taking my word for it.

## How I learned

I have been learning programming and data for more than two years, in three ways.

**University.** Systems Engineering at Universidad ECOTEC (2022–2026, graduating in December 2026). Since December
2026 I am also studying a master's in Business Intelligence and Data Science at Universidad Espíritu Santo (UEES).

**Online courses**, in the order I completed them. Credential IDs are on my
[LinkedIn profile](https://www.linkedin.com/in/erick-g-571a7b3b4).

| Date | Certificate | Issuer |
|---|---|---|
| Nov 2024 | CCNA: Introduction to Networks | Cisco |
| Dec 2024 | SQL – Principiante a Avanzado | Udemy |
| Jan 2025 | Hacking Ético y Ciberseguridad | Udemy |
| May 2026 | Networking para Redes IP · Seguridad Informática | Udemy |
| Jul 2026 | Google Data Analytics Professional Certificate | Google |
| Aug 2026 | IBM Machine Learning Professional Certificate | IBM |
| Sep 2026 | Inteligencia Artificial | EBAC |
| Oct 2026 | Microsoft Office Specialist: Excel Associate (Office 2019) | Microsoft |

**Building projects.** Most of what is in these repositories I learned by building it, from official documentation,
each project around one new tool or concept. That is why the list of tools is long but my depth is not the same in all
of them; [Tools, by how much I have used them](#tools-by-how-much-i-have-used-them) says where I stand with each one.

Each project has a step-by-step guide (`docs/GUIA_PASO_A_PASO.md`, in Spanish) with the reasoning behind every step
and interview questions with their answers.

## How to read this portfolio

- **These are independent projects, not paid work.** I chose public datasets with real problems (late data,
  duplicates, schema drift, silent failures) and built each project the way I would expect to be asked to at work:
  tests, CI, written design decisions and a section on what went wrong.
- **Deployed vs. local is stated explicitly.** The [Ecuador Labor Observatory](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec)
  runs on free cloud tiers (GitHub Actions, PostgreSQL on Neon, Streamlit Community Cloud). The other projects run
  locally with Docker or on emulators (LocalStack, kind), and each README says so.
- **Large files are not in Git.** Trained models, Power BI files and processed datasets are published as GitHub
  Release assets and downloaded with a checksum-verified script.
- **Why some repositories have few commits.** I worked on the first projects locally, on my own computer, and
  published them to GitHub in November 2026 with a single "first version" commit per repository, so their history
  does not show the work step by step; their guides explain each step. The [labor observatory's history](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/commits/main/observatorio-laboral-ec)
  shows how I work in small steps: one commit per phase, from the project structure to publication.
- **Bilingual documentation.** Every repository has its READMEs in full in English (`README.md`) and
  Spanish (`README.es.md`).

## How I work with AI

I build with AI coding assistants, the way many data teams already do. They write a lot of the code fast; I do the
engineering around it:

- **I decide what to build.** The problem, the data source, the architecture and the trade-offs, written down as
  design decisions before the code.
- **I define what "correct" means.** Reconciliation against the source, tests that block publication, failure drills
  (`docker kill`, killed processes, defective days) and baselines that the model has to beat.
- **I don't trust output I haven't checked.** Every number on this page comes from a test or a run I can reproduce,
  and the READMEs report what failed, not only what worked.

Pick any file in these repositories and ask me about it: why it exists, how it works and what I would change.

## Measured results

| Result | Evidence |
|---|---|
| **20 of 20** official labor rates reproduced from survey microdata and checked by tests in a scheduled weekly pipeline | [Observatory: pipeline runs](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec-pipeline.yml) |
| **0 duplicates and 0 lost messages** in bronze and silver after 3 `docker kill` (2.9 million messages) | [Streaming: verification](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/streaming-github-redpanda-spark/reports/metricas/recuperacion/verificacion.json) |
| **41.2 million** trips loaded; source = fact + quarantine, difference **0** across 12 months | [Taxi warehouse: reconciliation](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/blob/main/dw-taxis-nyc-sqlserver/reports/tablas/cuadre_fuente.csv) |
| **410** backfill runs and 6,405 logged quality checks | [Airflow: results](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/airflow-apis-postgres/reports/resultados.json) |
| AUC **0.98 offline but 0.50 in production** with a naive join; **0.65 in both** with a bitemporal join | [Bitemporal warehouse: leakage](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/almacen-bitemporal/reports/fuga.json) |
| **0 anomalies** in 21,466 Delta Lake versions checked one by one, with 434 processes killed | [Delta ACID: campaigns](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/blob/main/delta-acid-concurrencia/reports/campanas.json) |
| **92.50–99.96%** fewer pages read in nine query tuning experiments | [SQL tuning: experiments](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/blob/main/tuning-sqlserver-citibike/reports/tablas/experimentos_tuning.csv) |

## Featured projects

### [Ecuador Labor Observatory](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec) · automated data platform

[![CI](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec.yml/badge.svg)](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec.yml)
[![Weekly pipeline](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec-pipeline.yml/badge.svg)](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/observatorio-laboral-ec-pipeline.yml)

Public survey microdata loaded into PostgreSQL and modeled with dbt, scheduled weekly on GitHub Actions on free cloud
tiers: incremental dbt models, 37 dbt tests that block publication, freshness checks, a containerized API and a
public app.

[Live app](https://observatorio-laboral-ec.streamlit.app/?lang=en) ·
[Code](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/src/observatorio) ·
[dbt models](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/dbt) ·
[Tests](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/tests) ·
[Architecture](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec#architecture) ·
[Decisions](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/observatorio-laboral-ec/docs/adr)

### [GitHub activity streaming](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/streaming-github-redpanda-spark) · Redpanda, Spark, Delta Lake

[![CI](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/streaming-github-redpanda-spark.yml/badge.svg)](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/actions/workflows/streaming-github-redpanda-spark.yml)

11.4 million public events replayed through bronze, silver and gold layers with event-time windows, bounded
deduplication and idempotent writes. Runs locally on one node.

[Code](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/streaming-github-redpanda-spark/src/streaming_gh) ·
[Tests](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/streaming-github-redpanda-spark/tests) ·
[Measurements](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/streaming-github-redpanda-spark/reports)

## What I can already do on a team

- **Build pipelines that can run twice.** Idempotent loads, watermarks, atomic partition switches and backfills that resume.
- **Make data reconcile.** Control totals against the source, quarantine with a reason, and tests that stop publication.
- **Operate the infrastructure underneath.** Terraform, Ansible, Docker, CI and recovery drills, shown in
  [ANDES-HOMELAB](https://github.com/GUAR-NIX/ANDES-HOMELAB): a lab server rebuilt from Git in 7 min 19 s and 6 of 6 recovery drills passed.
- **Write decisions down.** Architecture decision records, what failed and how each result was measured.

## What I want to learn next on the job

Working with production data owned by other teams, on-call and incident response for pipelines, and cost management
on a managed cloud warehouse (Snowflake, BigQuery or Databricks). These are the parts a solo portfolio cannot teach.

## More data engineering projects

| Project | Stack | Measured |
|---|---|---|
| [Bitemporal warehouse](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/almacen-bitemporal) | DuckDB, Hypothesis, scikit-learn | Incremental = full rebuild on 2,000 random histories; 0.66 s vs 18.6 s per day at 200,000 customers |
| [CDC from live Wikipedia](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/cdc-wikipedia-delta) | PostgreSQL logical replication, Delta Lake | 167,793 live changes, 9 injected failures, 0 rows different |
| [Delta Lake ACID under fire](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/delta-acid-concurrencia) | delta-rs, multiprocessing, PostgreSQL | 434 processes killed, 0 anomalies; write skew measured |
| [Lakehouse performance lab](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/laboratorio-rendimiento-lakehouse) | TPC-H SF10, DuckDB, DataFusion, Delta Lake | 22 queries with identical results in 32 layout and engine combinations |
| [Scheduled ingestion](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/airflow-apis-postgres) | Airflow, PostgreSQL, Docker Compose | 384 daily and 26 yearly runs, with checks that stop the DAG |
| [Lakehouse](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/lakehouse-iceberg-trino-nessie) | Iceberg, Trino, Nessie, MinIO | A defective day fails 3 of 7 checks and never reaches `main` |
| [Asset-based data stack](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/modern-data-stack-dagster-dbt) | Dagster, dbt, DuckDB, MinIO | 177.5 million observations, 45 quality checks |
| [NYC taxi warehouse](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/tree/main/dw-taxis-nyc-sqlserver) | SQL Server, columnstore, partitioning | Partition `SWITCH` in 12–221 ms |
| [SQL performance lab](https://github.com/GUAR-NIX/PORTAFOLIO-SQL/tree/main/tuning-sqlserver-citibike) | SQL Server, execution plans | 260 measured runs |
| [Serverless earthquake alerts](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD/tree/main/serverless-sismos-localstack) | Terraform, Lambda, DynamoDB (AWS emulated) | 2,080 repeated events, 0 duplicates |

## Repositories

| Repository | Focus |
|---|---|
| [PORTAFOLIO-CLOUD](https://github.com/GUAR-NIX/PORTAFOLIO-CLOUD) | Eleven data engineering and cloud projects |
| [PORTAFOLIO-SQL](https://github.com/GUAR-NIX/PORTAFOLIO-SQL) | Data warehouses and query tuning in SQL Server and PostgreSQL |
| [ANDES-HOMELAB](https://github.com/GUAR-NIX/ANDES-HOMELAB) | Infrastructure, security and disaster recovery lab |
| [PORTAFOLIO-PYTHON](https://github.com/GUAR-NIX/PORTAFOLIO-PYTHON) | Reproducible analysis of public data |
| [PORTAFOLIO-ML](https://github.com/GUAR-NIX/PORTAFOLIO-ML) | Machine learning with temporal validation and APIs |
| [PORTAFOLIO-IA](https://github.com/GUAR-NIX/PORTAFOLIO-IA) | Local LLM applications evaluated against baselines |

## Tools, by how much I have used them

| Level | Tools |
|---|---|
| **Every day: in almost every project** | Python (pandas, pytest), SQL, Git, GitHub Actions |
| **Used in more than one project** | PostgreSQL, SQL Server (T-SQL), DuckDB, dbt, Docker, Delta Lake, Terraform, FastAPI, Streamlit, Power BI, Prometheus and Grafana, Linux and Bash |
| **Used in a single project, to learn how it works** | Airflow, Dagster, Spark, Redpanda (Kafka API), Iceberg, Trino, Nessie, Kubernetes, Ansible, Wazuh |
| **Outside data engineering** | Machine learning (scikit-learn, LightGBM, PyTorch) and local LLMs (Ollama), in PORTAFOLIO-ML and PORTAFOLIO-IA |

*If you have time for only one conversation, ask me about the labor observatory: Python, SQL, PostgreSQL and dbt in a
pipeline that runs every week.*
