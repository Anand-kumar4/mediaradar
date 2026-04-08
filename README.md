# mediaradar
Social Media Intelligence Platform — AWS Data Engineering Portfolio Project
# MediaRadar 📡

> Social Media Intelligence Platform — Senior Data Engineering Portfolio Project

## What is MediaRadar?

MediaRadar is a production-grade data platform that ingests, processes, and 
surfaces intelligence from social media sources in near real-time. Built to 
simulate how a B2B SaaS company (BrandPulse) delivers brand and trend 
intelligence to marketing teams.

## Problem Statement

Brands are flying blind on social media. Topics trend and fade within hours, 
sentiment shifts overnight, and competitors move fast. MediaRadar tracks 
signals across Reddit, YouTube, News, and Hacker News — processing raw data 
into actionable intelligence.

## Architecture

> Architecture diagram coming end of Week 1

**Medallion Architecture on AWS:**
- Bronze Layer — Raw data ingested from all sources (S3)
- Silver Layer — Cleaned, deduplicated, standardised (S3 + Glue)
- Gold Layer   — Aggregated, business-ready, modelled (S3 + Athena)
- Serving      — Power BI dashboards via Athena + RDS Postgres

## Data Sources

| Source       | Method     | Frequency   |
|-------------|------------|-------------|
| Reddit       | PRAW API   | Every 6 hrs |
| YouTube      | Data API v3| Every 6 hrs |
| NewsAPI      | REST API   | Every 3 hrs |
| Hacker News  | REST API   | Every 6 hrs |

## Tech Stack

**AWS:** Lambda, Kinesis, S3, Glue, Step Functions, Athena, 
Lake Formation, EventBridge, RDS, CloudFormation, IAM, CloudWatch

**Languages:** Python, PySpark, SQL

**DevOps:** Azure DevOps, Git

**BI:** Power BI

## Project Structure
mediaradar/
├── infrastructure/   # CloudFormation templates
├── src/
│   ├── ingestion/    # Lambda functions per source
│   ├── processing/   # Glue jobs (Bronze→Silver→Gold)
│   └── serving/      # Athena views, RDS models
├── pipelines/        # Step Functions definitions
├── config/           # Dev and prod configs
├── tests/            # Unit tests
└── docs/             # Architecture diagrams, schemas

## Build Progress

- [x] Week 1 — Foundation & POC
- [ ] Week 2 — Ingestion Layer (Hardening)
- [ ] Week 3 — Bronze to Silver Processing
- [ ] Week 4 — Silver to Gold Processing
- [ ] Week 5 — Orchestration (Step Functions)
- [ ] Week 6 — Serving Layer & Dashboards
- [ ] Week 7 — CI/CD & Monitoring
- [ ] Week 8 — Cleanup & Documentation

## Author

**Anand Kumar** — Senior Data Engineer  
[LinkedIn](https://linkedin.com/in/anandks18) | 
[GitHub](https://github.com/Anand-kumar4)