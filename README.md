# Awesome-Data-AI-App-Marketplace

## Top Data & AI App Marketplace Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Cloud Data & AI App Exchanges, Native Data Apps, Connector Hubs, Model & Dataset Registries, and Open Data Portals*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data & AI App Marketplaces**. These ecosystems enable organizations, data engineers, and AI builders to publish, discover, govern, and deploy native data applications, third-party datasets, pre-trained foundation models, ETL/streaming connectors, and reusable transformation packages directly inside cloud data platforms or self-hosted hubs.



**Examples** include Databricks Marketplace, Snowflake Marketplace, AWS Data Exchange, Google Cloud Marketplace, Azure Marketplace, Salesforce AppExchange, Confluent Hub, Fivetran Connectors, dbt Hub, and Hugging Face (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source data portals & dataset marketplaces (`CKAN`, `Dataverse`, `OpenDataSoft / Magda`), open data-sharing & catalog protocols (`Delta Sharing`, `Unity Catalog`, `DataHub`, `OpenMetadata`), open AI model/app hubs & registries (`Ollama Library`, `LocalAI`, `MLflow Model Registry`, `Dify`, `Open-WebUI`), and open connector & transformation ecosystems (`Airbyte`, `Meltano Hub`, `dbt Packages`, `Strimzi / Kafka Connect`) — ideal for platform architects, AI engineers, and enterprises building internal or public Data & AI exchanges.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[CKAN](https://github.com)**  

  The world's leading open-source data management and data portal software powering national, enterprise, and research data marketplaces with rich metadata, APIs, and harvesting.



- **[Delta Sharing (Linux Foundation)](https://github.com)**  

  Open protocol for secure real-time exchange of large datasets across cloud platforms and compute engines—forming the open backbone of modern data marketplaces.



- **[Unity Catalog (Open Source)](https://github.com)**  

  Open, multi-modal catalog for data and AI governing tabular datasets, unstructured volumes, AI tools/functions, and open Delta Sharing endpoints across engines.



- **[Airbyte](https://github.com)**  

  Leading open-source data integration platform and connector marketplace offering 350+ community and certified connectors plus a low-code Connector Development Kit (CDK).



- **[Meltano & Meltano Hub](https://github.com)**  

  Open-source Singer tap/target registry and GitOps-native ELT framework indexing hundreds of community-maintained data extractors, loaders, and utilities.



- **[Harvard Dataverse](https://github.com)**  

  Open-source research data repository and exchange web application enabling organizations and universities to publish, cite (DOI), version, and share structured datasets.



- **[Magda](https://github.com)**  

  Federated, open-source data catalog and marketplace platform designed to crawl, index, enrich, and search disparate organizational data assets in one portal.



- **[DataHub](https://github.com)** & **[OpenMetadata](https://github.com)**  

  Modern open-source metadata platforms and internal data product marketplaces featuring schema discovery, lineage graphs, ownership, and data access workflows.



- **[MLflow (Model Registry & AI Gateway)](https://github.com)**  

  Industry-standard open-source ML lifecycle platform providing a centralized model and prompt registry for cataloging, versioning, and deploying internal AI models.



- **[Dify](https://github.com)**  

  Open-source LLM application development platform featuring an internal template marketplace, visual agentic workflows, RAG pipelines, and instant web-app publishing.



- **[Open-WebUI](https://github.com)**  

  Extensible, self-hosted AI workspace and community hub (`Open WebUI Community`) for sharing custom models, Modelfiles, Python tools, and prompt pipelines across teams.



- **[Ollama](https://github.com)**  

  Lightweight open-source local LLM runtime paired with a curated open model registry for pulling, customizing, and serving open-weight models via simple tags.



- **[Streamlit](https://github.com)** & **[Gradio](https://github.com)**  

  Foundational open-source Python frameworks powering interactive Data & AI apps, live model demos, and self-service analytics tools inside modern marketplaces.



- **[Apache Polaris (Incubating)](https://github.com)**  

  Vendor-neutral open-source Iceberg REST Catalog enabling multi-engine cross-cloud table discovery, credential vending, and governed dataset sharing.



- **[Ocean Protocol (`ocean.py` / Aquarius)](https://github.com)**  

  Open-source decentralized data exchange stack enabling tokenized dataset publishing, access control, and privacy-preserving Compute-to-Data execution.



- **[Amundsen (Linux Foundation)](https://github.com)**  

  Open-source data discovery and metadata engine built by Lyft to help analysts and data scientists find, understand, and trust internal tables and dashboards.



- **[Pulp / Harbor](https://github.com)**  

  CNCF-graduated open-source OCI artifact registry capable of storing, scanning, signing, and distributing containerized Data/AI apps, Helm charts, and ML model bundles.



### Additional Strong Open-Source Options



- **[dbt-utils & dbt-expectations](https://github.com)** as flagship open-source packages powering reusable analytics engineering workflows.

- **[Apache Kafka Connect & Debezium](https://github.com)** for open-source Change Data Capture (CDC) streaming connectors across operational databases.

- **[Hugging Face `huggingface_hub` & `datasets`](https://github.com)** for programmatic Python access to open-source model weights, evaluation benchmarks, and Parquet datasets.

- **[Backstage (Spotify)](https://github.com)** for building internal developer and data-product portals with self-service templates and catalog plugins.

- Many community **Awesome Data Apps & MCP Server Registries** indexing plug-and-play AI tool connectors and interactive data templates.



**Frameworks for building custom systems**: Combine **CKAN / DataHub** (dataset & data-product catalog), **Delta Sharing + Apache Polaris** (open cross-cloud data exchange), **Airbyte / Meltano** (connector marketplace), **Dify + Streamlit** (AI & Data app runtime), and **MLflow / Harbor** (model & artifact registry) for a sovereign Data & AI App Marketplace.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
