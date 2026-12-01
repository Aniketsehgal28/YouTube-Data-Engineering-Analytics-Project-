# YouTube Data Engineering and Analytics Project

## Overview

This project explores a data pipeline and analytics workflow for regional YouTube trending videos. The goal is to ingest the dataset, store and transform it in AWS, query the results, and present useful trends in a dashboard.

## Dataset

The project uses the [YouTube Trending Video Dataset on Kaggle](https://www.kaggle.com/datasets/datasnaek/youtube-new). It contains region-specific CSV and JSON data, including video details, publication time, tags, views, likes, comments, and category identifiers.

## Planned architecture

The diagram shows the intended design described for this project. It is a planning view, not evidence that the services have been deployed.

```mermaid
flowchart LR
    source["Kaggle regional dataset"] --> raw["Amazon S3: source data"]
    raw --> glue["AWS Glue and PySpark: catalog and transform"]
    glue --> curated["Amazon S3: curated data"]
    curated --> athena["Amazon Athena: SQL analysis"]
    athena --> quicksight["Amazon QuickSight: dashboards"]
    lambda["AWS Lambda: planned automation"] -.-> raw
    iam["AWS IAM: access control"] -.-> raw
```

## AWS services in scope

- **Amazon S3** stores the source and processed data.
- **AWS Glue** supports data discovery and transformation.
- **AWS Lambda** is intended for serverless automation.
- **Amazon Athena** queries data stored in S3.
- **Amazon QuickSight** presents analysis in dashboards.
- **AWS IAM** controls access to AWS resources.

## Repository files

- `lambda_function.py`
- `pyspark_code.py`
- `s3_cli_command.sh`
- `Screenshot 2026-09-14 002047.png`

## Current status

The repository contains the files listed above. Setup, configuration, execution, and deployment instructions are not yet documented here, so the planned workflow should not be treated as a verified deployment.
