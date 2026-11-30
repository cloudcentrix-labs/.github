# Cloudcentrix Labs

Working examples from [Cloudcentrix](https://cloudcentrix.co.za), a cloud and data engineering consultancy in Centurion, South Africa. We build and run AWS and Snowflake platforms, and these repositories show how we approach the problems we write about.

Every repository is small enough to read in one sitting, runs or validates in CI, and says plainly what has and has not been tested.

## Repositories

| Repository | What it shows |
|---|---|
| [iceberg-lakehouse](https://github.com/cloudcentrix-labs/iceberg-lakehouse) | Apache Iceberg row-level deletes for GDPR and POPIA erasure, time travel, tags, branches and partition evolution, all runnable locally |
| [dbt-snowflake-slim-ci](https://github.com/cloudcentrix-labs/dbt-snowflake-slim-ci) | A layered dbt project with Slim CI that builds only what a change touched, with a template for dbt Projects on Snowflake |
| [streamlit-snowflake-embed](https://github.com/cloudcentrix-labs/streamlit-snowflake-embed) | A Streamlit in Snowflake app and the server-side flow for embedding it in your own pages |
| [aws-terraform-foundations](https://github.com/cloudcentrix-labs/aws-terraform-foundations) | Terraform modules for remote state, an S3 data lake and cost guardrails on AWS |
| [snowflake-platform-foundations](https://github.com/cloudcentrix-labs/snowflake-platform-foundations) | An account baseline: role hierarchy, warehouse sizing, zero-copy dev refreshes, DCM Projects and AI gateway governance |
| [snowflake-data-pipelines](https://github.com/cloudcentrix-labs/snowflake-data-pipelines) | Ingestion with COPY and Snowpipe, error tables that keep the rows a load rejects, dynamic table chains using adaptive refresh, and semantic view materializations |

## Our stack

![AWS](https://img.shields.io/badge/AWS-FF4000?style=flat-square) ![Snowflake](https://img.shields.io/badge/Snowflake-FF4000?style=flat-square&logo=snowflake&logoColor=white) ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-FF4000?style=flat-square&logo=apachespark&logoColor=white) ![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-FF4000?style=flat-square) ![dbt](https://img.shields.io/badge/dbt-FF4000?style=flat-square) ![Databricks](https://img.shields.io/badge/Databricks-FF4000?style=flat-square&logo=databricks&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4000?style=flat-square&logo=streamlit&logoColor=white) ![Python](https://img.shields.io/badge/Python-FF4000?style=flat-square&logo=python&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-FF4000?style=flat-square&logo=terraform&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-FF4000?style=flat-square&logo=githubactions&logoColor=white)

The same tools we use on client platforms, and the ones these repositories are built with.

## Read the thinking behind them

Each repository links to the article it accompanies on the [Cloudcentrix blog](https://cloudcentrix.co.za/blog).

## Work with us

These are reference implementations, not client code. Client work stays private. If you want this kind of engineering on your own platform, [start a conversation](https://cloudcentrix.co.za/contact).
