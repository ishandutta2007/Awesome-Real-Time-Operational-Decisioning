# Awesome-Real-Time-Operational-Decisioning

# Top Real-Time Operational Decisioning Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Business Rule Engines, DMN Decision Models & Complex Event Processing*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Real-Time Operational Decisioning**. These tools evaluate business rules, decision models, and event patterns as data arrives—approving loans, flagging fraud, routing claims, and triggering workflows in milliseconds rather than batch cycles.

**Examples** include Palantir Real-Time Decision Engine, FICO Decision Management, Drools, Taktile, Alloy, Oscilar, InRule, Camunda, Temporal, Pega, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature and standards-compliant open-source foundation**, particularly for Java-centric enterprise decisioning. **Apache KIE / Drools** is the reference implementation with 99.91% DMN TCK conformance and the PHREAK algorithm for complex rule evaluation . **Camunda 7** (Apache 2.0 Community Edition) and its community forks (**Operaton**, **CIB seven**) provide BPMN/DMN orchestration with open governance . **GoRules Zen Engine** offers microsecond-latency decision tables in Rust/NodeJS . **SparkRules** brings Drools-style DRL to Python with Spark integration and regulatory audit trails . The gap versus SaaS is managed operations and domain-specific accelerators—no open-source project matches FICO's pre-built lending scores or Palantir's ontology-driven decisioning out of the box.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[FICO Decision Management](https://www.fico.com/)**  
  Enterprise decisioning suite with pre-built scores and models for credit risk, fraud, and collections; combines predictive analytics with business rules execution. The benchmark for regulated lending decisions.

- **[Taktile](https://taktile.com/)**  
  Decision engine for fintech and financial services; combines no-code rule building with ML model integration for credit, onboarding, and transaction monitoring decisions.

- **[Alloy](https://www.alloy.com/)**  
  Identity decisioning platform for fraud prevention and compliance; orchestrates KYC/AML checks, watchlist screening, and risk scoring across data sources in real time.

- **[Oscilar](https://oscilar.com/)**  
  AI-powered risk decisioning platform for fraud and compliance; combines rules, ML models, and external data for real-time transaction and onboarding decisions.

- **[InRule](https://inrule.com/)**  
  Business rules management system (BRMS) with a .NET-centric engine; supports decision modeling, rule authoring, and execution for insurance, banking, and healthcare workflows.

- **[Camunda](https://camunda.com/)**  
  Process orchestration platform with BPMN and DMN engines. Camunda 8 uses Zeebe (distributed, event-sourced workflow engine) for high-throughput, horizontally scalable decision and process execution . Commercial enterprise offering with cloud and self-managed options.

- **[Pega](https://www.pega.com/)**  
  Enterprise decisioning and workflow platform with predictive analytics, adaptive decisioning, and case management; widely deployed in financial services, insurance, and telecom.

## Open-Source GitHub Projects

- **[Apache KIE / Drools](https://github.com/apache/incubator-kie-drools)**  
  The leading open-source Java rule engine (Apache 2.0) with **99.91% DMN TCK conformance**, RETE/PHREAK pattern matching, DMN decision tables, and Complex Event Processing (CEP). Includes Kogito for cloud-native microservices. The reference implementation for standards-based business rule execution .

- **[Camunda 7 Community Edition](https://github.com/camunda/camunda-bpm-platform)**  
  BPMN process engine with integrated DMN decision evaluation (Apache 2.0). Includes Modeler, Cockpit, and Tasklist. Widely deployed for approval workflows and decision automation in Java enterprises . **Note**: Camunda 8 uses a different architecture (Zeebe) and is primarily commercial.

- **[Operaton](https://github.com/operaton/operaton)**  
  Community-driven fork of Camunda 7 (Apache 2.0) providing a drop-in open replacement for BPMN and DMN execution without vendor lock-in. For organizations maintaining Camunda 7 workflows under open governance .

- **[GoRules Zen Engine](https://github.com/gorules/zen)**  
  Ultra-fast decision engine (MIT) in Rust and NodeJS for DMN-like decision tables and JSON rule evaluation. Executes decision graphs in **microseconds**; bindings for Python, NodeJS, Go, and Rust. Best for microservices requiring high-performance, low-latency decision table execution .

- **[SparkRules](https://pypi.org/project/sparkrules/)**  
  Python business rule engine with **Drools-style DRL syntax**, explainable decisions, and regulatory-grade audit trails. Includes decision tables, adverse-action notice generation (ECOA/FCRA, GDPR Article 22), and PySpark integration for distributed rule evaluation. No JVM required .

### Additional Strong Open-Source Options

- **RuleGo** — Lightweight Go-based rule engine (Apache 2.0) for event-driven decision orchestration; supports dynamic rule chains, message routing, and IoT decision flows .
- **Flowable** — BPMN/DMN engine (Apache 2.0) with native BPMN 2.0, CMMN 1.1, and DMN 1.2 support; balanced Java enterprise option .
- **FlinkCEP** — Complex Event Processing library for Apache Flink; detects event sequences and patterns (e.g., "A followed by B within 30s, not preceded by C") in streaming data . Part of Apache Flink, not a standalone rule engine.
- **CIB seven** — Independent open-source fork of Camunda 7 with regular security and dependency updates .

**Frameworks for building custom systems**: For **standards-compliant DMN and complex rule logic**, **Apache KIE / Drools** is the reference implementation . For **BPMN process orchestration with DMN decisions**, **Camunda 7 Community** or its community forks (Operaton, CIB seven) provide open governance . For **microsecond-latency decision tables in polyglot microservices**, **GoRules Zen Engine** is the performance choice . For **Python-native rule authoring with Spark scale**, **SparkRules** brings DRL syntax and audit trails without a JVM . For **event-pattern detection** (sequences, temporal constraints), **FlinkCEP** handles CEP within a broader Flink streaming pipeline . None of these match FICO's pre-built domain models or Palantir's ontology-driven decisioning—open-source gives you the engine, not the domain accelerators.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Decision engines vs. CEP vs. workflow orchestration**: Drools and GoRules evaluate rules and decision tables against facts. FlinkCEP detects event patterns in streams. Camunda orchestrates long-running processes with human tasks. These solve different problems and are often used together .
- **DMN conformance varies**: Apache KIE / Drools reports 99.91% DMN TCK conformance . Other engines may not cover the full standard. Verify decision table semantics (hit policies, input entries) against your requirements.
- **Camunda 7 vs. Camunda 8**: Camunda 7 Community is Apache 2.0 and self-hostable. Camunda 8 uses Zeebe (distributed, event-sourced architecture) and is primarily commercial . Community forks (Operaton, CIB seven) preserve Camunda 7 under open governance .
- **SparkRules audit features are domain-specific**: Adverse-action notice generation for ECOA/FCRA and GDPR Article 22 is built in . Other engines require custom implementation of regulatory explainability.

---

**Made for enterprise architects, rules developers, and platform engineers evaluating real-time decisioning infrastructure.**  
Let's make operational decisioning more open, standards-compliant, and honestly scoped.
