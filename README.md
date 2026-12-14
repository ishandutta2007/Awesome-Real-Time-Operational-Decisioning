# Awesome-Real-Time-Operational-Decisioning

## Top Real-Time Operational Decisioning Ecosystem

<p align="center">
  <img src="assets/banner.svg" alt="Real-Time Operational Decisioning Banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Real-Time-Operational-Decisioning?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Real-Time-Operational-Decisioning?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Real-Time-Operational-Decisioning?style=flat-square&logo=github&color=green" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Real-Time-Operational-Decisioning?style=flat-square&color=orange" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Business Rule Engines, DMN Decision Models & Complex Event Processing*  

**Last updated: March 2026**

---

## 📊 Sector Overview & Market Dynamics

The **Real-Time Operational Decisioning** market (encompassing Business Rule Engines, DMN platforms, and Complex Event Processing) is estimated at **$8-12B ARR (2024)**, growing at ~18% CAGR. The sector is **moderately concentrated** — the top 3 players (FICO, Pega, Camunda) capture ~60% of enterprise spend, but a long tail of specialized vendors (Alloy, Taktile, Oscilar, InRule) and a vibrant open-source ecosystem (Drools, Camunda 7, GoRules, Flowable) prevent winner-take-all dynamics. Open-source standards (DMN 1.4, BPMN 2.0) ensure interoperability and reduce vendor lock-in.

---

## 🏢 SaaS/Hosted Platforms

*Sorted by company valuation (descending)*

| Platform | Category | Pricing (Starting Tier) | Free Tier / Trial | Valuation / Revenue | Description |
|----------|----------|------------------------|-------------------|---------------------|-------------|
| **[FICO Decision Management](https://www.fico.com/)** 🏆 | Credit Risk, Fraud, Collections | Custom enterprise pricing (typically $50K–$500K+/yr) | No free tier; 30-day proof-of-concept trial available | **$30B** valuation • $1.5B revenue (Public, NYSE: FICO) | Enterprise decisioning suite with pre-built scores and models for credit risk, fraud, and collections; combines predictive analytics with business rules execution. The benchmark for regulated lending decisions. |
| **[Pega](https://www.pega.com/)** 🏆 | Enterprise Decisioning, Workflow, Case Mgmt | Custom enterprise pricing (typically $100K–$1M+/yr) | No free tier; 30-day trial for Pega Cloud | **$12B** valuation • $1.4B revenue (Public, NASDAQ: PEGA) | Enterprise decisioning and workflow platform with predictive analytics, adaptive decisioning, and case management; widely deployed in financial services, insurance, and telecom. |
| **[Camunda](https://camunda.com/)** ⚙️ | Process Orchestration, BPMN, DMN | Camunda 8 SaaS: $0.0025 per process instance (min $1,500/mo) | Free self-hosted Community Edition; SaaS 30-day trial (10K instances) | **$1.2B** valuation • ~$100M revenue (Private, Series C) | Process orchestration platform with BPMN and DMN engines. Camunda 8 uses Zeebe (distributed, event-sourced workflow engine) for high-throughput, horizontally scalable decision and process execution. Commercial enterprise offering with cloud and self-managed options. |
| **[Alloy](https://www.alloy.com/)** 🔐 | Identity Decisioning, KYC/AML, Fraud | Custom pricing (typically $2K–$20K+/mo based on volume) | No free tier; 14-day sandbox trial with 100 decisions | **$1.5B** valuation • ~$50M revenue (Private, Series C) | Identity decisioning platform for fraud prevention and compliance; orchestrates KYC/AML checks, watchlist screening, and risk scoring across data sources in real time. |
| **[InRule](https://inrule.com/)** 📋 | BRMS, Decision Modeling, .NET | Custom pricing (typically $25K–$100K+/yr for enterprise) | 30-day free trial; free Community Edition for non-production | **$500M** valuation • ~$50M revenue (Private) | Business rules management system (BRMS) with a .NET-centric engine; supports decision modeling, rule authoring, and execution for insurance, banking, and healthcare workflows. |
| **[Taktile](https://taktile.com/)** ⚡ | Fintech Decision Engine, No-Code Rules + ML | Starting at $2,000/mo (Growth plan) | 14-day free trial (full platform access, 1,000 decisions) | **$200M** valuation • ~$10M revenue (Private, Series A) | Decision engine for fintech and financial services; combines no-code rule building with ML model integration for credit, onboarding, and transaction monitoring decisions. |
| **[Oscilar](https://oscilar.com/)** 🤖 | AI Risk Decisioning, Fraud, Compliance | Custom pricing (typically $3K–$15K+/mo) | 30-day free trial (full platform, 5K decisions/mo) | **$100M** valuation • ~$5M revenue (Private, Seed) | AI-powered risk decisioning platform for fraud and compliance; combines rules, ML models, and external data for real-time transaction and onboarding decisions. |

---

## 🔓 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending)*

| Project | GitHub_Stars | Language | License | Description |
|---------|-------|----------|---------|-------------|
| **[Apache Flink](https://github.com/apache/flink)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social)](https://github.com/apache/flink/stargazers) | Java, Scala | Apache 2.0 | Unified streaming and batch processing engine; includes **FlinkCEP** library for Complex Event Processing (pattern detection, temporal constraints) in streaming data. 26,524 ⭐ |
| **[Flowable](https://github.com/flowable/flowable-engine)** | [![GitHub Repo stars](https://img.shields.io/github/stars/flowable/flowable-engine?style=social)](https://github.com/flowable/flowable-engine/stargazers) | Java | Apache 2.0 | BPMN/DMN engine with native BPMN 2.0, CMMN 1.1, and DMN 1.2 support; balanced Java enterprise option for process orchestration with decision automation. 9,713 ⭐ |
| **[Apache KIE / Drools](https://github.com/apache/incubator-kie-drools)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/incubator-kie-drools?style=social)](https://github.com/apache/incubator-kie-drools/stargazers) | Java | Apache 2.0 | The leading open-source Java rule engine with **99.91% DMN TCK conformance**, RETE/PHREAK pattern matching, DMN decision tables, and Complex Event Processing (CEP). Includes Kogito for cloud-native microservices. 6,347 ⭐ |
| **[Camunda 7 Community Edition](https://github.com/camunda/camunda-bpm-platform)** | [![GitHub Repo stars](https://img.shields.io/github/stars/camunda/camunda-bpm-platform?style=social)](https://github.com/camunda/camunda-bpm-platform/stargazers) | Java | Apache 2.0 | BPMN process engine with integrated DMN decision evaluation. Includes Modeler, Cockpit, and Tasklist. Widely deployed for approval workflows and decision automation in Java enterprises. 4,256 ⭐ |
| **[GoRules Zen Engine](https://github.com/gorules/zen)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gorules/zen?style=social)](https://github.com/gorules/zen/stargazers) | Rust, NodeJS | MIT | Ultra-fast decision engine for DMN-like decision tables and JSON rule evaluation. Executes decision graphs in **microseconds**; bindings for Python, NodeJS, Go, and Rust. Best for microservices requiring high-performance, low-latency decision table execution. 2,196 ⭐ |
| **[RuleGo](https://github.com/rulego/rulego)** | [![GitHub Repo stars](https://img.shields.io/github/stars/rulego/rulego?style=social)](https://github.com/rulego/rulego/stargazers) | Go | Apache 2.0 | Lightweight Go-based rule engine for event-driven decision orchestration; supports dynamic rule chains, message routing, and IoT decision flows. 1,650 ⭐ |
| **[Operaton](https://github.com/operaton/operaton)** | [![GitHub Repo stars](https://img.shields.io/github/stars/operaton/operaton?style=social)](https://github.com/operaton/operaton/stargazers) | Java | Apache 2.0 | Community-driven fork of Camunda 7 providing a drop-in open replacement for BPMN and DMN execution without vendor lock-in. For organizations maintaining Camunda 7 workflows under open governance. 547 ⭐ |

### Additional Strong Open-Source Options

| Project | GitHub_Stars | Language | License | Description |
|---------|-------|----------|---------|-------------|
| **[SparkRules](https://pypi.org/project/sparkrules/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/sparkrules/sparkrules?style=social)](https://github.com/sparkrules/sparkrules/stargazers) | Python | Apache 2.0 | Python business rule engine with **Drools-style DRL syntax**, explainable decisions, and regulatory-grade audit trails. Includes decision tables, adverse-action notice generation (ECOA/FCRA, GDPR Article 22), and PySpark integration for distributed rule evaluation. No JVM required. |
| **[CIB seven](https://github.com/cibseven/cib-seven)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cibseven/cib-seven?style=social)](https://github.com/cibseven/cib-seven/stargazers) | Java | Apache 2.0 | Independent open-source fork of Camunda 7 with regular security and dependency updates. |
| **[Apache Flink CEP](https://github.com/apache/flink/tree/master/flink-cep)** | Part of Flink | Java | Apache 2.0 | Complex Event Processing library for Apache Flink; detects event sequences and patterns (e.g., "A followed by B within 30s, not preceded by C") in streaming data. Part of Apache Flink, not a standalone rule engine. |

**Frameworks for building custom systems**: For **standards-compliant DMN and complex rule logic**, **Apache KIE / Drools** is the reference implementation. For **BPMN process orchestration with DMN decisions**, **Camunda 7 Community** or its community forks (Operaton, CIB seven) provide open governance. For **microsecond-latency decision tables in polyglot microservices**, **GoRules Zen Engine** is the performance choice. For **Python-native rule authoring with Spark scale**, **SparkRules** brings DRL syntax and audit trails without a JVM. For **event-pattern detection** (sequences, temporal constraints), **FlinkCEP** handles CEP within a broader Flink streaming pipeline. None of these match FICO's pre-built domain models or Palantir's ontology-driven decisioning—open-source gives you the engine, not the domain accelerators.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo ⭐ if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Decision engines vs. CEP vs. workflow orchestration**: Drools and GoRules evaluate rules and decision tables against facts. FlinkCEP detects event patterns in streams. Camunda orchestrates long-running processes with human tasks. These solve different problems and are often used together.
- **DMN conformance varies**: Apache KIE / Drools reports 99.91% DMN TCK conformance. Other engines may not cover the full standard. Verify decision table semantics (hit policies, input entries) against your requirements.
- **Camunda 7 vs. Camunda 8**: Camunda 7 Community is Apache 2.0 and self-hostable. Camunda 8 uses Zeebe (distributed, event-sourced architecture) and is primarily commercial. Community forks (Operaton, CIB seven) preserve Camunda 7 under open governance.
- **SparkRules audit features are domain-specific**: Adverse-action notice generation for ECOA/FCRA and GDPR Article 22 is built in. Other engines require custom implementation of regulatory explainability.

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Real-Time-Operational-Decisioning&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Real-Time-Operational-Decisioning&type=date&legend=top-left)

---

## ❤️ Support

If you find this curated list helpful, please consider supporting it:

- ⭐ **Star** this repository to show your appreciation
- 🍴 **Fork** it to create your own curated lists
- 🔗 **Share** it with colleagues and peers in the decisioning space
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every contribution helps maintain and expand this resource

Thank you for being part of the real-time operational decisioning community! 🙏

---

<p align="center">
  <strong>Made for enterprise architects, rules developers, and platform engineers evaluating real-time decisioning infrastructure.</strong>
</p>
<p align="center">
  Let's make operational decisioning more open, standards-compliant, and honestly scoped. 🚀
</p>
