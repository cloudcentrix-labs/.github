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

![AWS](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/aws.svg) ![Snowflake](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/snowflake.svg) ![Apache Spark](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/apache-spark.svg) ![Apache Iceberg](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/apache-iceberg.svg) ![dbt](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/dbt.svg) ![Databricks](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/databricks.svg) ![Streamlit](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/streamlit.svg) ![Python](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/python.svg) ![Terraform](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/terraform.svg) ![GitHub Actions](https://raw.githubusercontent.com/cloudcentrix-labs/.github/main/profile/stack/github-actions.svg)

The same tools we use on client platforms, and the ones these repositories are built with.

## Read the thinking behind them

Each repository links to the article it accompanies on the [Cloudcentrix blog](https://cloudcentrix.co.za/blog).

## Work with us

These are reference implementations, not client code. Client work stays private. If you want this kind of engineering on your own platform, [start a conversation](https://cloudcentrix.co.za/contact).
