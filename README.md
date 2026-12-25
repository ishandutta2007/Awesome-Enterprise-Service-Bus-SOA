# Awesome-Enterprise-Service-Bus-SOA

# Top Enterprise Service Bus & SOA Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Enterprise Service Buses (ESBs), Service-Oriented Architecture (SOA), Enterprise Integration Patterns (EIP), API Mediation & Protocol Transformation, Event-Driven Messaging & B2B/EDI Gateways*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Service Bus (ESB) & SOA**. These integration runtimes, message brokers, and mediation engines decouple legacy mainframes, ERPs, SOAP/XML services, and modern cloud microservices—providing content-based routing, protocol bridging (SOAP, REST, gRPC, JMS, AMQP, AS4, FTP), schema transformation, distributed transactions, and API governance.

**Examples** include Oracle SOA Suite & Oracle Integration, MuleSoft Anypoint Platform, IBM App Connect Enterprise, TIBCO ActiveMatrix BusinessWorks, WSO2 Enterprise Integrator (Choreo/Micro Integrator), Boomi Enterprise Platform, Software AG webMethods (IBM), Red Hat Fuse (Red Hat Application Foundations), Apache Camel (Commercial/Enterprise Support), and Solace PubSub+ (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship open-source ESBs and EIP routing engines (Apache Camel, WSO2 Micro Integrator, Mule CE, Apache ServiceMix, Apache Synapse, OpenESB), visual dataflow and low-code integration orchestrators (Apache NiFi, n8n, Activepieces, Node-RED), message brokers (Apache ActiveMQ Artemis, RabbitMQ, Apache Kafka, NATS), and API/B2B gateways (Apache APISIX, Kong, Smooks, Bots EDI) — ideal for integration architects, middleware engineers, enterprise developers, and platform teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle SOA Suite & Oracle Integration 3 (OIC)](https://oracle.com)**  
  Enterprise-grade Service-Oriented Architecture and integration platform uniting BPEL process orchestration, Oracle Service Bus (OSB) mediation, B2B/EDI adapters, and cloud iPaaS connectivity.

- **[MuleSoft Anypoint Platform (Salesforce)](https://mulesoft.com)**  
  Enterprise API-led connectivity and ESB platform bridging legacy mainframes, SAP, Salesforce, databases, and cloud services via Mule runtime engines and DataWeave transformations.

- **[IBM App Connect Enterprise (formerly IBM Integration Bus)](https://ibm.com)**  
  Hybrid enterprise integration and ESB suite connecting applications across on-premises and multi-cloud environments with pre-built smart connectors and visual message flows.

- **[TIBCO ActiveMatrix BusinessWorks & Cloud Integration](https://tibco.com)**  
  Mission-critical enterprise integration platform renowned for high-throughput service orchestration, zero-coding visual development, and hybrid container/on-prem deployment.

- **[WSO2 Enterprise Integrator / Choreo & Micro Integrator](https://wso2.com)**  
  Cloud-native enterprise integration platform uniting API management, Micro Integrator ESB, Ballerina integration language, and SaaS Choreo control plane.

- **[Boomi Enterprise Platform](https://boomi.com)**  
  Cloud-native iPaaS and service integration suite combining low-code visual pipelines, API gateways, Master Data Hub synchronization, and distributed hybrid runtime Atoms.

- **[Software AG webMethods (by IBM)](https://ibm.com)**  
  Enterprise ESB, B2B/EDI gateway, and API management suite providing hybrid integration, managed file transfer (MFT), and microservices runtime governance.

- **[Red Hat Application Foundations (formerly Red Hat Fuse)](https://redhat.com)**  
  Commercial enterprise support and hardened builds of Apache Camel, Apache Kafka (AMQ Streams), and Debezium for distributed hybrid integration.

- **[Apache Camel Commercial Distributions (OpenLogic / Red Hat / Kaoto)](https://apache.org)**  
  Enterprise-supported distributions and visual designers around Apache Camel offering 24/7 production SLAs, CVE backports, and enterprise SAP/mainframe connectors.

- **[Solace PubSub+ Event Broker & Event Mesh](https://solace.com)**  
  Enterprise event-driven SOA broker supporting dynamic topic routing and protocol translation across JMS, AMQP, MQTT, REST, and WebSockets in real time.

## Open-Source GitHub Projects

- **[Apache Camel (`apache/camel`)](https://github.com)**  
  Flagship open-source Java integration framework implementing all Enterprise Integration Patterns (EIP) across 300+ components (SOAP/CXF, JMS, Kafka, SAP, JDBC, REST, AMQP, AS4, FTP) with Camel K and Kamelets.

- **[WSO2 Micro Integrator (`wso2/micro-integrator`)](https://github.com)**  
  Cloud-native, open-source Enterprise Service Bus (ESB) runtime featuring visual VS Code sequence design, message mediation, XSLT/JSON transformations, and legacy SOAP/REST service orchestration.

- **[Apache NiFi (`apache/nifi`)](https://github.com)**  
  Comprehensive open-source visual dataflow and system mediation platform engineered for enterprise routing, schema conversion, backpressure control, and end-to-end provenance across HTTP, JDBC, Kafka, and SFTP.

- **[Apache ServiceMix (`apache/servicemix`) & Apache Karaf (`apache/karaf`)](https://github.com)**  
  Mature Apache Foundation open-source ESB container and OSGi runtime uniting Apache Camel, Apache CXF (WS-* / REST services), and ActiveMQ in a modular enterprise runtime.

- **[Apache CXF (`apache/cxf`)](https://github.com)**  
  Industry-standard open-source services framework for building and mediating SOA web services supporting JAX-WS, JAX-RS, SOAP 1.1/1.2, WS-Security, WS-ReliableMessaging, and WSDL code generation.

- **[Apache Synapse (`apache/synapse`)](https://github.com)**  
  Lightweight, high-performance open-source ESB and XML/JSON mediation engine supporting non-blocking HTTP/HTTPS transport, load balancing, failover, and XSLT/XPath routing.

- **[OpenESB (`OpenESB-Community/openesb-core`)](https://github.com)**  
  Community-maintained open-source JBI-based Enterprise Service Bus offering BPEL 2.0 orchestration, NetBeans visual composite-app design, and enterprise database/JMS adapters.

- **[Ballerina (`ballerina-platform/ballerina-lang`)](https://github.com)**  
  Modern, open-source cloud-native programming language created by WSO2 with first-class network primitives, sequence-diagram visualization, and built-in SOAP/REST/gRPC/Kafka connectors.

- **[Redpanda Connect (formerly Benthos `redpanda-data/connect`)](https://github.com)**  
  Ultra-fast, single-binary open-source stream processor and message mediation hub written in Go with stateless Bloblang mappings and native connectors for Kafka, NATS, HTTP, gRPC, SQL, and S3.

- **[Apache ActiveMQ Artemis (`apache/activemq-artemis`)](https://github.com)**  
  High-performance open-source multi-protocol message broker powering enterprise SOA messaging across JMS 2.0/3.0, AMQP 1.0, MQTT, STOMP, and OpenWire.

- **[RabbitMQ (`rabbitmq/rabbitmq-server`) & NATS (`nats-io/nats-server`)](https://github.com)**  
  Battle-tested open-source message brokers providing topic exchanges, request-reply RPC patterns, dead-letter routing, and high-throughput microservice messaging.

- **[Apache Kafka (`apache/kafka`)](https://github.com)**  
  Foundational open-source distributed event streaming platform serving as the modern asynchronous backbone for event-driven Service-Oriented Architectures.

- **[Apache APISIX (`apache/apisix`) & Kong Gateway (`Kong/kong`)](https://github.com)**  
  High-performance open-source API gateways handling SOAP-to-REST/gRPC protocol transcoding, JWT/OIDC/mTLS security, rate limiting, and dynamic upstream service routing.

- **[GraphQL Mesh (The Guild `ardatan/graphql-mesh`)](https://github.com)**  
  Open-source federated service gateway unifying legacy SOAP/WSDL endpoints, OpenAPI/REST services, gRPC, SQL databases, and Kafka streams behind a single type-safe GraphQL layer.

- **[n8n (`n8n-io/n8n`) & Activepieces (`activepieces/activepieces`)](https://github.com)**  
  Modern self-hostable workflow automation and iPaaS platforms bridging REST webhooks, XML/JSON transformations, SaaS APIs, and human-in-the-loop approvals.

- **[Smooks (`smooks/smooks`)](https://github.com)**  
  Extensible open-source Java framework for building event-driven XML, EDI (EDIFACT/X12), CSV, and JSON message transformation pipelines inside Apache Camel and ESB flows.

- **[Bots EDI (`bots-edi/bots`)](https://github.com)**  
  Open-source B2B Electronic Data Interchange (EDI) translator supporting EDIFACT, ANSI X12, Tradacoms, and XML for automated supply-chain and ERP order mediation.

- **[Temporal (`temporalio/temporal`) & Camunda 7 Community (`camunda/camunda-bpm-platform`)](https://github.com)**  
  Leading open-source BPMN 2.0 workflow and durable saga orchestration engines replacing legacy BPEL servers for long-running, fault-tolerant SOA business processes.

- **[Kaoto (`KaotoIO/kaoto`) & Apache Hop (`apache/hop`)](https://github.com)**  
  Visual open-source integration designers providing drag-and-drop low-code editors for building Apache Camel routes, Kamelets, and enterprise ETL pipelines.
