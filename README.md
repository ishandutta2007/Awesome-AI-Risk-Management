![Awesome AI Risk Management Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome-AI-Risk-Management

## Top AI Risk Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on AI Governance, Risk & Compliance (AI GRC), Model Risk Management (MRM), Fairness/Bias Auditing & Regulatory Alignment (EU AI Act / NIST AI RMF / ISO 42001)*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **AI Risk Management**. These tools maintain centralized AI inventories, assess algorithmic fairness, drift, robustness, and security risks, automate regulatory compliance workflows (EU AI Act, NIST AI RMF, ISO/IEC 42001), generate auditable validation reports, and enforce lifecycle governance gates across predictive ML and generative AI systems.



**Examples** include Zscaler AI Risk Management, Holistic AI, Credo AI, ModelOp, FairNow, Monitaur, IBM watsonx.governance, Trustible, CalypsoAI, and Protect AI (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, algorithmic bias and fairness testing, AI governance & compliance portals, model risk validation, explainability, and AI-BOM tracking — ideal for AI risk managers, GRC leads, MLOps engineers, and compliance architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted AI Risk Management Platforms](#️-saas--hosted-ai-risk-management-platforms)
- [🛠️ Open-Source AI Risk Management Projects](#️-open-source-ai-risk-management-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global AI governance, risk, and compliance (AI GRC) and model risk management market is estimated at **$1.5B–$2.5B+ in 2026–2027**, growing rapidly at 30%+ CAGR as enterprises operationalize the EU AI Act, NIST AI RMF, and ISO/IEC 42001. The sector is **moderately fragmented** with active M&A consolidation—major cybersecurity and GRC incumbents (IBM, Zscaler, Palo Alto Networks, F5, AuditBoard) compete alongside specialized venture-backed startups rather than a single winner-take-all leader.

## ☁️ SaaS / Hosted AI Risk Management Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM watsonx.governance](https://ibm.com)** | End-to-end AI governance toolkit automating risk monitoring, lineage capture, hallucination and bias detection, and regulatory compliance workflows across multi-vendor models. | Starts at $0.60/resource unit (Essential); Enterprise custom | Lite plan: Free forever up to 3 use cases, 1 inventory, 200 RUs | ~$62B+ IBM revenue / $200B+ market cap |
| **[Zscaler AI Risk Management](https://zscaler.com)** | Enterprise AI visibility and risk management platform that discovers shadow AI usage, scores generative AI application risk, enforces real-time DLP/access controls, and audits compliance posture. | Starts at ~$72/user/yr (Essentials); up to $375+/user/yr | 30-day targeted add-on trial / custom enterprise demo | $3.35B FY26 revenue / ~$50B market cap |
| **[Protect AI](https://protectai.com)** | MLSecOps and AI risk management suite (now Palo Alto Networks Prisma AIRS) delivering AI-BOM, model supply-chain vulnerability scanning, posture management, and runtime threat defense. | Credit-based / API runtime per 1B monthly tokens (Prisma AIRS) | Custom enterprise PoC & demo only (no public self-serve trial) | ~$700M acquisition by Palo Alto Networks (2025) |
| **[CalypsoAI](https://calypsoai.com)** | Enterprise AI security and risk management platform (now F5 AI Guardrails / Red Team) pairing automated adversarial red-teaming with real-time inference guardrails and audit trails. | Starts at ~$100,000/yr (12-month enterprise contract) | Custom enterprise PoC & demo only (no public self-serve trial) | ~$180M acquisition by F5 (2025) / $10M–$19M est. ARR |
| **[Credo AI](https://credo.ai)** | AI governance and risk management suite providing customizable Policy Packs, automated technical risk assessments, model cards, and audit-ready compliance mapping to NIST AI RMF and ISO 42001. | Starts at ~$25,000+/yr (scaled by AI use cases governed) | Custom enterprise pilot / PoC only (no public self-serve trial) | $41.3M raised / ~$4M–$8M est. ARR |
| **[ModelOp](https://modelop.com)** | Enterprise AI governance and Model Risk Management (MRM) software automating lifecycle controls, risk scoring, approval workflows, and compliance monitoring across models. | Starts at ~$50,000+/yr (scaled by models & deployment) | Custom enterprise demo only (no public self-serve trial) | $17M raised / ~$5M–$50M est. revenue |
| **[Monitaur](https://monitaur.ai)** | Model governance and assurance software delivering auditable policy enforcement, fairness/drift validation, and lifecycle documentation tailored for regulated industries. | Starts at ~$30,000+/yr (scaled by models monitored) | Custom enterprise demo only (no public self-serve trial) | $25M–$50M est. valuation / $1M–$3.4M est. ARR |
| **[Holistic AI](https://holisticai.com)** | Enterprise AI governance, risk, and compliance (AI GRC) platform offering automated bias, robustness, and privacy audits alongside centralized AI system inventories and EU AI Act readiness. | Starts at ~$25,000+/yr (enterprise annual subscription) | Custom enterprise demo only (no public self-serve trial) | ~$8M–$13M est. ARR |
| **[Trustible](https://trustible.ai)** | Responsible AI governance platform enabling organizations to inventory AI use cases, conduct algorithmic impact assessments, track global AI regulations, and manage risk mitigations. | Starts at ~$15,000+/yr (mid-market & enterprise annual) | Custom guided demo only (no public self-serve trial) | $7.69M raised (Seed-stage) |
| **[FairNow](https://fairnow.ai)** | AI governance and risk management platform (acquired by AuditBoard) simplifying bias testing, regulatory compliance documentation, and continuous fairness monitoring. | Starts at ~$20,000+/yr (via AuditBoard enterprise suite) | Custom enterprise demo only (no public self-serve trial) | Acquired by AuditBoard (2025) / $3.5M seed |



## 🛠️ Open-Source AI Risk Management Projects

- **[MLflow Model Registry](https://github.com/mlflow/mlflow)** [![GitHub stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Open-source MLOps registry serving as a central AI model inventory with version lineage, alias-based approval gates, evaluation artifact logging, and audit metadata.

- **[SHAP (SHapley Additive exPlanations)](https://github.com/shap/shap)** [![GitHub stars](https://img.shields.io/github/stars/shap/shap?style=social&color=white)](https://github.com/shap/shap/stargazers)  
  Industry-standard open-source game-theoretic explainability library used by model risk management teams to audit feature contributions and validate model logic.

- **[Evidently AI](https://github.com/evidentlyai/evidently)** [![GitHub stars](https://img.shields.io/github/stars/evidentlyai/evidently?style=social&color=white)](https://github.com/evidentlyai/evidently/stargazers)  
  Open-source ML and LLM observability framework generating interactive data drift, model degradation, and hallucination/quality evaluation reports for ongoing risk monitoring.

- **[Giskard](https://github.com/Giskard-AI/giskard)** [![GitHub stars](https://img.shields.io/github/stars/Giskard-AI/giskard?style=social&color=white)](https://github.com/Giskard-AI/giskard/stargazers)  
  Open-source AI testing and risk scanning framework that detects bias, hallucinations, prompt injection, and data leakage in ML and LLM applications prior to deployment.

- **[NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)** [![GitHub stars](https://img.shields.io/github/stars/NVIDIA/NeMo-Guardrails?style=social&color=white)](https://github.com/NVIDIA/NeMo-Guardrails/stargazers)  
  Open-source toolkit for adding programmable safety, topical, and security guardrails to LLM-based conversational systems.

- **[Guardrails AI](https://github.com/guardrails-ai/guardrails)** [![GitHub stars](https://img.shields.io/github/stars/guardrails-ai/guardrails?style=social&color=white)](https://github.com/guardrails-ai/guardrails/stargazers)  
  Open-source Python framework for adding structural, type, and quality risk validators to LLM outputs in production.

- **[CISO Assistant (Intuitem)](https://github.com/intuitem/ciso-assistant-community)** [![GitHub stars](https://img.shields.io/github/stars/intuitem/ciso-assistant-community?style=social&color=white)](https://github.com/intuitem/ciso-assistant-community/stargazers)  
  Self-hosted open-source GRC and risk management platform featuring built-in compliance frameworks for the EU AI Act, NIST AI RMF, and ISO/IEC 42001 alongside risk registers.

- **[Deepchecks](https://github.com/deepchecks/deepchecks)** [![GitHub stars](https://img.shields.io/github/stars/deepchecks/deepchecks?style=social&color=white)](https://github.com/deepchecks/deepchecks/stargazers)  
  Continuous validation suite for tabular, vision, and LLM pipelines covering data integrity, drift, and performance risks.

- **[IBM AI Fairness 360 (AIF360)](https://github.com/Trusted-AI/AIF360)** [![GitHub stars](https://img.shields.io/github/stars/Trusted-AI/AIF360?style=social&color=white)](https://github.com/Trusted-AI/AIF360/stargazers)  
  Extensible open-source toolkit providing 70+ fairness metrics and bias-mitigation algorithms to detect and remediate discriminatory outcomes across datasets and models.

- **[WhyLogs (WhyLabs)](https://github.com/whylabs/whylogs)** [![GitHub stars](https://img.shields.io/github/stars/whylabs/whylogs?style=social&color=white)](https://github.com/whylabs/whylogs/stargazers)  
  Lightweight open-source data and ML telemetry logging library enabling statistical profiling, drift detection, and constraint validation without exposing raw sensitive records.

- **[Alibi Detect (Seldon)](https://github.com/SeldonIO/alibi-detect)** [![GitHub stars](https://img.shields.io/github/stars/SeldonIO/alibi-detect?style=social&color=white)](https://github.com/SeldonIO/alibi-detect/stargazers)  
  Open-source Python library dedicated to outlier, adversarial, and concept-drift detection for model risk auditing.

- **[Microsoft Responsible AI Toolbox](https://github.com/microsoft/responsible-ai-toolbox)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/responsible-ai-toolbox?style=social&color=white)](https://github.com/microsoft/responsible-ai-toolbox/stargazers)  
  Comprehensive open-source suite integrating error analysis, model interpretability, causal inference, fairness assessment, and automated Responsible AI scorecards.

- **[Fairlearn](https://github.com/fairlearn/fairlearn)** [![GitHub stars](https://img.shields.io/github/stars/fairlearn/fairlearn?style=social&color=white)](https://github.com/fairlearn/fairlearn/stargazers)  
  Community-driven open-source Python library empowering data scientists and risk teams to assess demographic disparities and mitigate unfairness in machine learning systems.

- **[LLM Guard (Protect AI)](https://github.com/protectai/llm-guard)** [![GitHub stars](https://img.shields.io/github/stars/protectai/llm-guard?style=social&color=white)](https://github.com/protectai/llm-guard/stargazers)  
  Open-source security toolkit for sanitizing prompts, detecting PII/toxicity, and preventing prompt injection in LLM applications.

- **[Aequitas](https://github.com/dssg/aequitas)** [![GitHub stars](https://img.shields.io/github/stars/dssg/aequitas?style=social&color=white)](https://github.com/dssg/aequitas/stargazers)  
  Open-source bias and fairness audit toolkit for auditing machine learning models across demographic subgroups with actionable audit reports.

- **[CycloneDX AI-BOM / ML-BOM](https://github.com/CycloneDX/specification)** [![GitHub stars](https://img.shields.io/github/stars/CycloneDX/specification?style=social&color=white)](https://github.com/CycloneDX/specification/stargazers)  
  Open-source OWASP standard and tooling ecosystem for cataloging AI models, training datasets, hyperparameters, and third-party dependencies in auditable machine-readable inventories.

- **[AI Verify (IMDA Singapore)](https://github.com/aiverify-foundation/aiverify)** [![GitHub stars](https://img.shields.io/github/stars/aiverify-foundation/aiverify?style=social&color=white)](https://github.com/aiverify-foundation/aiverify/stargazers)  
  Open-source AI governance testing framework and toolkit validating AI systems against internationally recognized ethical and technical principles with standardized reports.

- **[Credo AI Lens](https://github.com/credo-ai/credoai_lens)** [![GitHub stars](https://img.shields.io/github/stars/credo-ai/credoai_lens?style=social&color=white)](https://github.com/credo-ai/credoai_lens/stargazers)  
  Open-source Python assessment framework that evaluates ML models and datasets for fairness, performance, privacy, and security risks while exporting structured governance evidence.

- **[Eramba](https://github.com/eramba)**  
  Open-source Governance, Risk, and Compliance (GRC) application supporting customizable risk registers, third-party vendor assessments, policy management, and audit workflows for AI systems.

- **[IBM AI FactSheets 360](https://github.com/IBM/AIF360)**  
  Open-source methodology, schemas, and Python tooling for automatically capturing model lifecycle metadata, lineage, and risk governance facts into auditable AI FactSheets.

- **[VerifyML](https://github.com/cylynx/verifyml)** [![GitHub stars](https://img.shields.io/github/stars/cylynx/verifyml?style=social&color=white)](https://github.com/cylynx/verifyml/stargazers)  
  Open-source model risk governance framework extending Google's Model Card Toolkit with automated fairness, explainability, and compliance tests inside CI/CD pipelines.

### 🌟 Additional Strong Open-Source Options

- **[Google Model Card Toolkit](https://github.com/tensorflow/model-card-toolkit)** [![GitHub stars](https://img.shields.io/github/stars/tensorflow/model-card-toolkit?style=social&color=white)](https://github.com/tensorflow/model-card-toolkit/stargazers) for automating standardized model card generation with dataset and fairness metrics.
- **[Dalex](https://github.com/ModelOriented/DALEX)** [![GitHub stars](https://img.shields.io/github/stars/ModelOriented/DALEX?style=social&color=white)](https://github.com/ModelOriented/DALEX/stargazers) for model-agnostic explainability, fairness auditing, and interactive model risk exploration in Python and R.
- **[NIST AI RMF Playbook & Resources](https://github.com/usnistgov/ai-rmf)** for structured open risk-management profiles, crosswalks, and governance controls.



**Frameworks for building custom systems**: Combine **CISO Assistant** or **MLflow Model Registry** (AI inventory & GRC risk register) with **Credo AI Lens + Fairlearn** (fairness & compliance audits), **Giskard + Evidently AI** (LLM/ML risk scanning & drift monitoring), and **SHAP** (explainability) for end-to-end open-source AI risk management.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-AI-Risk-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-AI-Risk-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome AI Risk Management**! If you find this curated list helpful, please consider **starring ⭐, forking 🍴, and sharing** the repository with your team and community.

☕ **[Sponsor / Buy me a coffee on GitHub](https://github.com/sponsors/ishandutta2007)**

- Technical risk auditing and fairness metrics support regulatory compliance (EU AI Act, NIST AI RMF, ISO 42001), but organizations must pair automated tooling with human oversight, legal review, and continuous production monitoring.
