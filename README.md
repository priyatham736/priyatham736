# Priyatham Allala

**Senior Security Engineer | Detection & Response Engineering**

[LinkedIn](https://linkedin.com/in/priyathamallala) · [Google Scholar](https://scholar.google.com/citations?user=vYMUytQAAAAJ&hl=en)

Senior Security Engineer at Microsoft with 10+ years of experience in security. I build detection platforms, production detections, and AI-assisted investigation workflows, starting out in security data science.

## Focus areas

- **Detection-as-code:** Version-controlled KQL detections and analytics in Microsoft Sentinel, with automated testing, CI/CD deployment, and validation against MITRE ATT&CK.
- **Identity and cloud attack-chain detections:** Correlating application consent, credential changes, and privileged-role assignments with access to sensitive cloud resources.
- **High-scale security telemetry:** Ingestion, normalization, enrichment, and data-quality monitoring for security telemetry at about 2 PB/day.
- **AI-assisted investigation:** Agentic workflows that gather and correlate evidence, and agents that triage alerts and explain their severity.

**Tools:** Python, PySpark, Spark, KQL, SQL, PowerShell, Kusto/ADX, Microsoft Sentinel, Microsoft Defender for Endpoint, Splunk, Elastic Security.

## Selected impact

- Built the **Azure Detection Platform from scratch** and operated telemetry and logging pipelines processing approximately **2 PB/day**, supporting production detections used by **15+ security teams**.
- Built and tuned **50+ production cloud-infrastructure detections** across identity, endpoint, network, cloud, and audit telemetry, with automated testing and CI/CD deployment.
- Reduced **false-positive volume by approximately 30%** by enriching alerts with near-real-time machine state and ownership data.
- Built an **agentic-AI First Responder** that gathers and correlates logs and enriches alert tickets, reducing initial investigation time from **approximately 2 hours to under 30 minutes**.
- Built data-quality monitors for critical detection sources and enrichments, reducing **detection circuit-breaker events by approximately 70%**.
- Refactored **50+ Spark detection pipelines** to resolve data skew and reduce **time-to-detect by almost 40%**.
- Led a migration from a legacy security-data architecture and optimized large-scale processing, delivering **$12M in annualized compute and storage savings**.
- Supported investigations into **10+ high-severity customer security incidents**, and worked directly with the Microsoft Sentinel product team on new data connectors.

## Patents

Co-inventor on four granted U.S. patents:

- [US12363163B2](https://patents.google.com/patent/US12363163B2/en): NLP based identification of cyberattack classifications
- [US12278734B2](https://patents.google.com/patent/US12278734B2/en): Blockchain and cloud connectivity-based self-registration and inventorying of enterprise IoT assets
- [US10511606B2](https://patents.google.com/patent/US10511606B2/en): Method of discovering and modeling actor and asset relationships across a cloud ecosystem
- [US10388040B2](https://patents.google.com/patent/US10388040B2/en): Modeling actor and asset relationships

## Certification

- Certified Azure Red Team Professional (CARTP)

## Portfolio (in progress)

These are personal projects published as public repositories using public or synthetic data. They are independent work and do not contain employer code or data.

| Repository | Description |
| --- | --- |
| `detection-rules` | Detection-as-code rules for identity and cloud attack chains, with automated tests against sample logs. |
| `ir-triage-toolkit` | Incident response triage tools and investigative playbooks for correlation and evidence gathering. |
| `agentic-first-responder` | An AI-assisted alert investigation prototype with guardrails and evaluation on sample incidents. |
