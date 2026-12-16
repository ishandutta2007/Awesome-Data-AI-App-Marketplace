<p align="center">
  <img src="assets/banner.svg" alt="Awesome Data & AI App Marketplace Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Aeesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Data-AI-App-Marketplace?style=flat-square" alt="Last Commit" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Data & AI App Marketplace

> **Curated directory of SaaS Data & AI Marketplaces, Cloud Data Exchanges, Native Data Apps, Connector Hubs, Model & Dataset Registries, and Open-Source Data Portals.**  
> *Last updated: December 2026*

This repository tracks notable **SaaS platforms** and **open-source projects** for **Data & AI App Marketplaces**. These ecosystems enable organizations, data engineers, and AI builders to publish, discover, govern, and deploy native data applications, third-party datasets, pre-trained foundation models, ETL/streaming connectors, and reusable transformation packages directly inside cloud data platforms or self-hosted hubs.

**Examples** include Microsoft Azure Marketplace, Google Cloud Analytics Hub, AWS Data Exchange, Salesforce AppExchange, Databricks Marketplace, Snowflake Marketplace, Hugging Face Hub, Confluent Hub, Fivetran Connectors, and dbt Hub.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The dedicated **Data Marketplace** sector is estimated at **$2.25B–$2.3B** in 2026 (growing at ~19–23% CAGR), while global spending on **AI models, platforms, and application marketplaces** has surged past **$64B–$83B+**. The market is **moderately to highly fragmented** at the edge—split across hyperscaler cloud exchanges (AWS, Azure, GCP), independent data-sharing clouds (Snowflake, Databricks), and specialized open-source AI/connector hubs (Hugging Face, dbt, Airbyte)—though hyperscalers are actively consolidating core enterprise data and AI workflows.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Azure Marketplace](https://microsoft.com)** | Cloud solutions and AI model catalog offering enterprise SaaS apps, Azure AI Foundry models, Power BI visuals, and managed data services. | Pay-as-you-go starting at $0.008/hr (B1s VM) + third-party marketplace app fees | 30-day free trial with $200 credit (excludes 3rd-party marketplace apps), 12 months of 20+ free services, and 65+ always-free services | ~$3.0T–$4.0T+ market cap (FY26 revenue: $331.83B) |
| **[Google Cloud Marketplace & Analytics Hub](https://google.com)** | Enterprise cloud catalog and BigQuery Analytics Hub enabling governed exchange of datasets, Vertex AI models, and pre-configured data infrastructure stacks. | BigQuery on-demand starting at $6.25/TiB queried; active storage at $0.02/GiB/month | Always-free tier: 1 TiB/month BigQuery query processing and 10 GiB/month active storage | ~$3.0T–$3.6T market cap (Alphabet FY25 revenue: $402.8B) |
| **[AWS Data Exchange & AWS Marketplace](https://amazon.com)** | Cloud catalog and data exchange allowing enterprises to subscribe to, license, and ingest third-party datasets, AI foundation models (Amazon Bedrock), and SaaS containers. | $0 platform fee; pay-as-you-go per dataset subscription + standard AWS S3 storage ($0.023/GB/mo) and data transfer | 1,000+ free/open data products with $0 subscription fee (standard AWS S3/query charges apply) | ~$2.71T market cap (Amazon FY25 revenue: $716.92B) |
| **[Salesforce AppExchange](https://salesforce.com)** | Enterprise cloud marketplace offering thousands of pre-built CRM extensions, Data Cloud connectors, AI agents, and industry analytics apps. | Salesforce Starter Suite at $25/user/month + third-party AppExchange app fees | 30-day free trial (no credit card required); Free Suite limited to 2 users | ~$250B+ market cap (FY26 revenue: $41.5B) |
| **[Databricks Marketplace](https://databricks.com)** | Open marketplace powered by the Delta Sharing protocol for discovering, evaluating, and consuming live datasets, Databricks Apps, ML models, and solution accelerators across clouds. | Pay-as-you-go starting at $0.07/DBU (AI/Model Serving) and $0.10–$0.15/DBU (Data Engineering) + cloud VM costs | 14-day free trial with ~$400 in trial credits (cloud infra costs separate); serverless Free Edition with daily compute/query quotas (non-commercial only) | $190B valuation (2026 private; $7B+ revenue run-rate) |
| **[Snowflake Marketplace](https://snowflake.com)** | Cloud data and native application marketplace enabling zero-copy access to live third-party datasets and Snowpark-powered Snowflake Native Apps directly inside customer accounts. | Standard Edition starting at ~$2.00/credit + ~$23/TB/month storage | 30-day free trial with $400 in usage credits (ends at 30 days or when $400 is consumed) | ~$90B–$116B market cap (FY26 revenue: $4.68B) |
| **[Hugging Face Hub](https://huggingface.co)** | The premier collaborative AI platform and marketplace hosting hundreds of thousands of open-weight models, curated datasets, and interactive Spaces web applications. | PRO plan at $9/month; Team plan at $20/user/month | Always-free tier: unlimited public models/datasets and basic ZeroGPU Spaces with standard queue priority | ~$12.9B valuation (Nvidia acquisition agreement, Sep 2026; ~$150M ARR) |
| **[Confluent Hub](https://confluent.io)** | Centralized registry of verified Apache Kafka connectors, SMT transformations, and stream-processing integrations for real-time event ecosystems. | Consumption-based (eCKUs, connectors, Flink) starting at ~$0.11/hr for Basic Kafka cluster | 30-day free trial with $400 in Confluent Cloud credits | $11B valuation (acquired by IBM, Mar 2026; FY25 revenue: $1.17B) |
| **[Fivetran Connectors Directory](https://fivetran.com)** | Managed ELT connector catalog featuring 500+ automated, zero-maintenance pipelines syncing SaaS apps, databases, and ERP systems into cloud warehouses. | Standard Plan starting at ~$500 per million Monthly Active Rows (MAR) + $5/connection base fee | 14-day free trial; always-free tier up to 500,000 MAR/month and 5,000 transformation runs | ~$5.6B–$5.87B valuation ($300M+ ARR standalone) |
| **[dbt Hub (dbt Labs)](https://getdbt.com)** | Official package registry for the dbt ecosystem enabling analytics engineers to install reusable SQL transformation models, macros, and data quality tests. | Starter (Team) tier starting at $100/user/month (up to 5 seats, 15,000 model builds/mo) | Always-free Developer tier: 1 developer seat, 1 project, up to 3,000 successful model builds/month | $4.2B valuation ($100M+ ARR standalone; merged with Fivetran in 2026) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub_Stars (descending):

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code workflow automation platform with a vast community marketplace of 400+ integrations, AI agent nodes, and reusable automation templates.

- **[Ollama](https://github.com/ollama/ollama)** [![GitHub_Stars](https://img.shields.io/github/stars/ollama/ollama?style=social&color=white)](https://github.com/ollama/ollama/stargazers)  
  Lightweight open-source local LLM runtime paired with a curated open model registry for pulling, customizing, and serving open-weight models via simple tags.

- **[Dify](https://github.com/langgenius/dify)** [![GitHub_Stars](https://img.shields.io/github/stars/langgenius/dify?style=social&color=white)](https://github.com/langgenius/dify/stargazers)  
  Open-source LLM application development platform featuring an internal template marketplace, visual agentic workflows, RAG pipelines, and instant web-app publishing.

- **[Open-WebUI](https://github.com/open-webui/open-webui)** [![GitHub_Stars](https://img.shields.io/github/stars/open-webui/open-webui?style=social&color=white)](https://github.com/open-webui/open-webui/stargazers)  
  Extensible, self-hosted AI workspace and community hub (`Open WebUI Community`) for sharing custom models, Modelfiles, Python tools, and prompt pipelines across teams.

- **[vLLM](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  High-throughput, memory-efficient LLM inference and serving engine powering self-hosted AI model marketplaces and OpenAI-compatible endpoints.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Modern, enterprise-ready open-source business intelligence and data exploration platform for building and sharing interactive data apps and dashboards.

- **[Streamlit](https://github.com/streamlit/streamlit)** [![GitHub_Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers)  
  Foundational open-source Python framework powering interactive Data & AI apps, live model demos, and self-service analytics tools inside modern marketplaces.

- **[Gradio](https://github.com/gradio-app/gradio)** [![GitHub_Stars](https://img.shields.io/github/stars/gradio-app/gradio?style=social&color=white)](https://github.com/gradio-app/gradio/stargazers)  
  Open-source Python library for rapidly building and sharing interactive machine learning web demos, APIs, and Hugging Face Spaces apps.

- **[Backstage (Spotify)](https://github.com/backstage/backstage)** [![GitHub_Stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers)  
  Open platform for building internal developer and data-product portals with self-service software templates, service catalogs, and plugin ecosystems.

- **[Harbor](https://github.com/goharbor/harbor)** [![GitHub_Stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF-graduated open-source OCI artifact registry capable of storing, scanning, signing, and distributing containerized Data/AI apps, Helm charts, and ML model bundles.

- **[MLflow](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Industry-standard open-source ML lifecycle platform providing a centralized model and prompt registry for cataloging, versioning, and deploying internal AI models.

- **[Airbyte](https://github.com/airbytehq/airbyte)** [![GitHub_Stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source data integration platform and connector marketplace offering 350+ community and certified connectors plus a low-code Connector Development Kit (CDK).

- **[Hugging Face `datasets`](https://github.com/huggingface/datasets)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/datasets?style=social&color=white)](https://github.com/huggingface/datasets/stargazers)  
  Open-source library for programmatic Python access, streaming, and sharing of large-scale AI/ML datasets and evaluation benchmarks.

- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** [![GitHub_Stars](https://img.shields.io/github/stars/open-metadata/OpenMetadata?style=social&color=white)](https://github.com/open-metadata/OpenMetadata/stargazers)  
  Unified open-source metadata platform and internal data product marketplace featuring schema discovery, lineage graphs, data quality, and governance workflows.

- **[dbt Core](https://github.com/dbt-labs/dbt-core)** [![GitHub_Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Open-source analytics engineering framework powering modular SQL transformations, testing, and the dbt package ecosystem.

- **[Debezium](https://github.com/debezium/debezium)** [![GitHub_Stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Distributed open-source Change Data Capture (CDC) platform providing Kafka Connect connectors to stream real-time database changes.

- **[DataHub](https://github.com/datahub-project/datahub)** [![GitHub_Stars](https://img.shields.io/github/stars/datahub-project/datahub?style=social&color=white)](https://github.com/datahub-project/datahub/stargazers)  
  Modern open-source metadata platform and internal data product marketplace featuring schema discovery, end-to-end lineage, ownership, and data access workflows.

- **[CKAN](https://github.com/ckan/ckan)** [![GitHub_Stars](https://img.shields.io/github/stars/ckan/ckan?style=social&color=white)](https://github.com/ckan/ckan/stargazers)  
  The world's leading open-source data management and data portal software powering national, enterprise, and research data marketplaces with rich metadata, APIs, and harvesting.

- **[Amundsen (Linux Foundation)](https://github.com/amundsen-io/amundsen)** [![GitHub_Stars](https://img.shields.io/github/stars/amundsen-io/amundsen?style=social&color=white)](https://github.com/amundsen-io/amundsen/stargazers)  
  Open-source data discovery and metadata engine built by Lyft to help analysts and data scientists find, understand, and trust internal tables and dashboards.

- **[Unity Catalog (Open Source)](https://github.com/unitycatalog/unitycatalog)** [![GitHub_Stars](https://img.shields.io/github/stars/unitycatalog/unitycatalog?style=social&color=white)](https://github.com/unitycatalog/unitycatalog/stargazers)  
  Open, multi-modal catalog for data and AI governing tabular datasets, unstructured volumes, AI tools/functions, and open Delta Sharing endpoints across engines.

- **[Meltano](https://github.com/meltano/meltano)** [![GitHub_Stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Open-source Singer tap/target registry and GitOps-native ELT framework indexing hundreds of community-maintained data extractors, loaders, and utilities.

- **[Apache Polaris (Incubating)](https://github.com/apache/polaris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/polaris?style=social&color=white)](https://github.com/apache/polaris/stargazers)  
  Vendor-neutral open-source Iceberg REST Catalog enabling multi-engine cross-cloud table discovery, credential vending, and governed dataset sharing.

- **[Harvard Dataverse](https://github.com/IQSS/dataverse)** [![GitHub_Stars](https://img.shields.io/github/stars/IQSS/dataverse?style=social&color=white)](https://github.com/IQSS/dataverse/stargazers)  
  Open-source research data repository and exchange web application enabling organizations and universities to publish, cite (DOI), version, and share structured datasets.

- **[Delta Sharing (Linux Foundation)](https://github.com/delta-io/delta-sharing)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta-sharing?style=social&color=white)](https://github.com/delta-io/delta-sharing/stargazers)  
  Open protocol for secure real-time exchange of large datasets across cloud platforms and compute engines—forming the open backbone of modern data marketplaces.

- **[Magda](https://github.com/magda-io/magda)** [![GitHub_Stars](https://img.shields.io/github/stars/magda-io/magda?style=social&color=white)](https://github.com/magda-io/magda/stargazers)  
  Federated, open-source data catalog and marketplace platform designed to crawl, index, enrich, and search disparate organizational data assets in one portal.

**Frameworks for building custom systems**: Combine **CKAN / DataHub** (dataset & data-product catalog), **Delta Sharing + Apache Polaris** (open cross-cloud data exchange), **Airbyte / Meltano** (connector marketplace), **Dify + Streamlit** (AI & Data app runtime), and **MLflow / Harbor** (model & artifact registry) for a sovereign Data & AI App Marketplace.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-AI-App-Marketplace&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-AI-App-Marketplace&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data & AI App Marketplace**! If you find this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new platforms and open-source tools
- 📢 **Share** it with your data engineering and AI communities
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pricing, free tier limits, valuations, and GitHub Stars_Counts are point-in-time estimates and subject to change.
