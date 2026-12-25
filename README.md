<div align="center">

![Awesome Enterprise Service Bus & SOA](./assets/banner.svg)

# 🚀 Awesome Enterprise Service Bus (ESB) & SOA

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /><a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

**Curated List of SaaS/Commercial iPaaS & ESB Platforms and Open-Source Enterprise Integration Projects**  
*Enterprise Service Buses (ESB) • Service-Oriented Architecture (SOA) • Enterprise Integration Patterns (EIP) • API Mediation & Protocol Transformation • Event-Driven Messaging & B2B/EDI Gateways*

**Last updated: December 2026**

</div>

---

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Enterprise Service Bus (ESB) & Service-Oriented Architecture (SOA)**. These integration runtimes, message brokers, and mediation engines decouple legacy mainframes, ERPs, SOAP/XML services, and modern cloud microservices—providing content-based routing, protocol bridging (SOAP, REST, gRPC, JMS, AMQP, AS4, FTP), schema transformation, distributed transactions, and API governance.

Whether you are an integration architect, middleware engineer, enterprise developer, or platform team evaluating **Apache Camel**, **MuleSoft Anypoint**, **IBM App Connect**, **Oracle Integration**, **WSO2**, **Boomi**, **n8n**, **Kong**, or **Apache Kafka**, this guide provides transparent pricing, free-tier limits, company scale, and live GitHub community metrics.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The traditional **Enterprise Service Bus (ESB)** market is valued at approximately **$1.1B–$3.8B** (growing at ~6–9.5% CAGR), while the broader **Integration Platform as a Service (iPaaS)** and cloud integration market has scaled to **$8.7B–$18.7B** in 2026 (growing at 16–30%+ CAGR). The sector exhibits a **dual market structure**: the enterprise ESB/iPaaS tier is **moderately concentrated** among major incumbents (IBM, Oracle, Salesforce/MuleSoft, Boomi, Cloud Software Group/TIBCO), whereas the mid-market, low-code automation, and open-source integration ecosystem is **highly fragmented** with specialized challengers competing on developer experience and cloud-native agility.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM App Connect Enterprise (formerly IBM Integration Bus)](https://ibm.com)** | Hybrid enterprise integration and ESB suite connecting applications across on-premises and multi-cloud environments with pre-built smart connectors and visual message flows. | Starts at ~$2,772/yr (~$231/mo) for 100k flow runs/yr, or ~$9,252/yr for 10k VPC hours/yr (SaaS on AWS) | 30-day free trial on AWS Marketplace; no permanent free-forever production tier | ~$67.5B annual revenue (IBM, FY2025) |
| **[Software AG webMethods (by IBM)](https://ibm.com)** | Enterprise ESB, B2B/EDI gateway, and API management suite providing hybrid integration, managed file transfer (MFT), and microservices runtime governance. | Enterprise annual subscription (quote-based by deployment type and transaction/MFT volume) | 30-day cloud evaluation trial via IBM (capped B2B transactions and protocol restrictions) | ~$67.5B annual revenue (IBM, FY2025) |
| **[Red Hat Application Foundations (formerly Red Hat Fuse)](https://redhat.com)** | Commercial enterprise support and hardened builds of Apache Camel, Apache Kafka (AMQ Streams), and Debezium for distributed hybrid integration. | Starts at ~$4,100/yr for a standard 2-core / 4-vCPU subscription | Free-forever Red Hat Developer Subscription ($0) for local dev/non-prod; 60-day evaluation for OpenShift | ~$67.5B annual revenue (IBM subsidiary, FY2025) |
| **[Oracle SOA Suite & Oracle Integration 3 (OIC)](https://oracle.com)** | Enterprise-grade Service-Oriented Architecture and integration platform uniting BPEL process orchestration, Oracle Service Bus (OSB) mediation, B2B/EDI adapters, and cloud iPaaS connectivity. | Starts at ~$0.64/hr (Standard) or ~$1.29/hr (Enterprise) per Message Pack (5,000 msgs/hr; 20,000 msgs/hr BYOL), billed 24/7 (~$460+/mo) | 30-day OCI Free Trial with $300 in cloud credits (OIC is not included in Always Free tier) | ~$67.4B annual revenue (Oracle, FY2026) |
| **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)** | Enterprise API-led connectivity and ESB platform bridging legacy mainframes, SAP, Salesforce, databases, and cloud services via Mule runtime engines and DataWeave transformations. | Starts at $2,000/mo ($24,000/yr billed annually) for entry-level packages, scaling with Mule Credits | 30-day free trial with full portfolio access; no credit card required | ~$41.5B annual revenue (Salesforce, FY2026) |
| **[TIBCO ActiveMatrix BusinessWorks & Cloud Integration](https://tibco.com)** | Mission-critical enterprise integration platform renowned for high-throughput service orchestration, zero-coding visual development, and hybrid container/on-prem deployment. | Enterprise annual subscription (starts in tens of thousands $/yr; quote-based by vCPU/app instances) | No self-service public free trial; 30-day trial available for adjacent API Management or sales-assisted PoC | ~$3.5B–$4B+ annual revenue (Cloud Software Group) |
| **[Boomi Enterprise Platform](https://boomi.com)** | Cloud-native iPaaS and service integration suite combining low-code visual pipelines, API gateways, Master Data Hub synchronization, and distributed hybrid runtime Atoms. | Starts at $99/mo (Pay-As-You-Go) + $0.05 per Boomi Message | 30-day free trial: unlimited processes/connections, test mode capped at 100 docs or 10 MB/execution, no prod scheduling | ~$1B ARR / $4B valuation (Boomi) |
| **[Apache Camel Commercial Distributions (OpenLogic / Red Hat / Kaoto)](https://apache.org)** | Enterprise-supported distributions and visual designers around Apache Camel offering 24/7 production SLAs, CVE backports, and enterprise SAP/mainframe connectors. | Enterprise support contract (OpenLogic quote-based by nodes/SLA; Red Hat starts ~$4,100/yr per 2-core block) | Open-source Apache Camel is free forever (Apache 2.0); OpenLogic offers a free readiness consultation | ~$644M annual revenue (Perforce / OpenLogic) |
| **[Solace PubSub+ Event Broker & Event Mesh](https://solace.com)** | Enterprise event-driven SOA broker supporting dynamic topic routing and protocol translation across JMS, AMQP, MQTT, REST, and WebSockets in real time. | Cloud tiers via AWS/Azure/GCP Marketplace or quote; self-managed Standard Edition is $0 | 15–30 day Solace Cloud trial (Enterprise-100 sandbox); self-managed Standard Edition free forever (1,000 connections, 10k msgs/s, 1 VPN, 800 GB spool) | ~$100.3M ARR / ~$352M valuation (Solace) |
| **[WSO2 Enterprise Integrator / Choreo & Micro Integrator](https://wso2.com)** | Cloud-native enterprise integration platform uniting API management, Micro Integrator ESB, Ballerina integration language, and SaaS Choreo control plane. | Starts at $150/component/mo (Pay-As-You-Go) plus infrastructure usage | Free-forever tier: 1 project, up to 5 components, $100/mo infrastructure credits, 2 environments (plus 30-day trial) | ~$100M ARR / $600M+ valuation (WSO2) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code, self-hostable workflow automation and iPaaS platform bridging REST webhooks, XML/JSON transformations, SaaS APIs, and AI-driven orchestration.

- **[Kong Gateway (`Kong/kong`)](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Cloud-native, high-performance open-source API gateway handling protocol transcoding, JWT/OIDC/mTLS security, rate limiting, and dynamic upstream service routing.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Foundational open-source distributed event streaming platform serving as the modern asynchronous backbone for event-driven Service-Oriented Architectures.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  Open-source no-code business automation and iPaaS tool with extensible TypeScript pieces for connecting APIs, webhooks, and enterprise SaaS apps.

- **[Dapr (`dapr/dapr`)](https://github.com/dapr/dapr)** [![GitHub_Stars](https://img.shields.io/github/stars/dapr/dapr?style=social&color=white)](https://github.com/dapr/dapr/stargazers)  
  Portable, event-driven runtime for building resilient microservices and SOA workflows with built-in pub/sub, state management, and service-to-service invocation.

- **[Temporal (`temporalio/temporal`)](https://github.com/temporalio/temporal)** [![GitHub_Stars](https://img.shields.io/github/stars/temporalio/temporal?style=social&color=white)](https://github.com/temporalio/temporal/stargazers)  
  Durable execution and saga orchestration engine replacing legacy BPEL servers for long-running, fault-tolerant SOA business processes.

- **[Node-RED (`node-red/node-red`)](https://github.com/node-red/node-red)** [![GitHub_Stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)  
  Low-code, flow-based programming tool for wiring together hardware devices, APIs, MQTT/AMQP brokers, and online services.

- **[NATS Server (`nats-io/nats-server`)](https://github.com/nats-io/nats-server)** [![GitHub_Stars](https://img.shields.io/github/stars/nats-io/nats-server?style=social&color=white)](https://github.com/nats-io/nats-server/stargazers)  
  High-performance, cloud-native messaging system and JetStream persistence engine for distributed SOA, edge computing, and microservices.

- **[Apache APISIX (`apache/apisix`)](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Dynamic, real-time, high-performance open-source API gateway supporting SOAP-to-REST/gRPC transcoding, traffic splitting, and observability.

- **[RabbitMQ (`rabbitmq/rabbitmq-server`)](https://github.com/rabbitmq/rabbitmq-server)** [![GitHub_Stars](https://img.shields.io/github/stars/rabbitmq/rabbitmq-server?style=social&color=white)](https://github.com/rabbitmq/rabbitmq-server/stargazers)  
  Widely deployed open-source message broker supporting AMQP, MQTT, STOMP, and flexible routing topologies for enterprise messaging.

- **[Apache Camel (`apache/camel`)](https://github.com/apache/camel)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/camel?style=social&color=white)](https://github.com/apache/camel/stargazers)  
  Flagship open-source Java integration framework implementing all Enterprise Integration Patterns (EIP) across 300+ components (SOAP/CXF, JMS, Kafka, SAP, JDBC, REST, AMQP, AS4, FTP) with Camel K and Kamelets.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Comprehensive open-source visual dataflow and system mediation platform engineered for enterprise routing, schema conversion, backpressure control, and end-to-end provenance across HTTP, JDBC, Kafka, and SFTP.

- **[Camunda 7 Community (`camunda/camunda-bpm-platform`)](https://github.com/camunda/camunda-bpm-platform)** [![GitHub_Stars](https://img.shields.io/github/stars/camunda/camunda-bpm-platform?style=social&color=white)](https://github.com/camunda/camunda-bpm-platform/stargazers)  
  Open-source BPMN 2.0 workflow and decision automation engine for orchestrating complex enterprise SOA processes and human tasks.

- **[GraphQL Mesh (`ardatan/graphql-mesh`)](https://github.com/ardatan/graphql-mesh)** [![GitHub_Stars](https://img.shields.io/github/stars/ardatan/graphql-mesh?style=social&color=white)](https://github.com/ardatan/graphql-mesh/stargazers)  
  Open-source federated service gateway unifying legacy SOAP/WSDL endpoints, OpenAPI/REST services, gRPC, SQL databases, and Kafka streams behind a single type-safe GraphQL layer.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Visual open-source data orchestration and metadata-driven ETL/integration platform for building portable data pipelines.

- **[Apache ActiveMQ Artemis (`apache/activemq-artemis`)](https://github.com/apache/activemq-artemis)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/activemq-artemis?style=social&color=white)](https://github.com/apache/activemq-artemis/stargazers)  
  High-performance, non-blocking multi-protocol message broker supporting JMS, AMQP, STOMP, MQTT, and OpenWire for enterprise ESB backbones.

- **[Apache Karaf (`apache/karaf`)](https://github.com/apache/karaf)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/karaf?style=social&color=white)](https://github.com/apache/karaf/stargazers)  
  Lightweight, polymorphic OSGi-based runtime container widely used to host Apache Camel routes, CXF services, and modular enterprise middleware.

- **[Smooks (`smooks/smooks`)](https://github.com/smooks/smooks)** [![GitHub_Stars](https://img.shields.io/github/stars/smooks/smooks?style=social&color=white)](https://github.com/smooks/smooks/stargazers)  
  Extensible open-source Java framework for building event-driven XML, EDI (EDIFACT/X12), CSV, and JSON message transformation pipelines inside Apache Camel and ESB flows.

- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com/wso2/micro-integrator)** [![GitHub_Stars](https://img.shields.io/github/stars/wso2/micro-integrator?style=social&color=white)](https://github.com/wso2/micro-integrator/stargazers)  
  Cloud-native, open-source Enterprise Service Bus (ESB) runtime featuring visual VS Code sequence design, message mediation, XSLT/JSON transformations, and legacy SOAP/REST service orchestration.

- **[Apache ServiceMix (`apache/servicemix`)](https://github.com/apache/servicemix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/servicemix?style=social&color=white)](https://github.com/apache/servicemix/stargazers)  
  Flexible, open-source integration container unifying Apache Camel, Apache CXF, Apache ActiveMQ, and Apache Karaf into a full-featured ESB.

- **[Bots EDI (`bots-edi/bots`)](https://github.com/bots-edi/bots)** [![GitHub_Stars](https://img.shields.io/github/stars/bots-edi/bots?style=social&color=white)](https://github.com/bots-edi/bots/stargazers)  
  Open-source B2B Electronic Data Interchange (EDI) translator supporting EDIFACT, ANSI X12, Tradacoms, and XML for automated supply-chain and ERP order mediation.

- **[Kaoto (`KaotoIO/kaoto`)](https://github.com/KaotoIO/kaoto)** [![GitHub_Stars](https://img.shields.io/github/stars/KaotoIO/kaoto?style=social&color=white)](https://github.com/KaotoIO/kaoto/stargazers)  
  Visual open-source integration designer providing a drag-and-drop low-code editor for building Apache Camel routes and Kamelets.

- **[Apache Synapse (`apache/synapse`)](https://github.com/apache/synapse)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/synapse?style=social&color=white)](https://github.com/apache/synapse/stargazers)  
  Lightweight, high-performance open-source Enterprise Service Bus (ESB) and mediation engine for XML/SOAP/REST routing and transformation.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Service-Bus-SOA&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Service-Bus-SOA&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Service Bus & SOA**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute your favorite ESB/SOA tools
- 📢 **Share** it with your architecture and platform engineering teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚖️ Disclaimer

Pricing, free-tier limits, company revenue/valuation figures, and GitHub Stars_Counts are compiled from public sources and may change over time. Always verify current terms directly with the respective vendor or repository.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Enterprise-Service-Bus-SOA&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Enterprise-Service-Bus-SOA_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Enterprise-Service-Bus-SOA_growth.svg">
  </picture>
</a>
