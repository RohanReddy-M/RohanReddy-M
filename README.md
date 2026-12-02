# Rohan Reddy M

**Cloud engineer · data & decision science**

I build systems end to end: analytics pipelines that turn raw data into decisions a business can act on, and cloud platforms with AI-powered incident response, from Terraform provisioning up.

---

## Olist Retention Radar

**[github.com/RohanReddy-M/olist-churn-llm-insights](https://github.com/RohanReddy-M/olist-churn-llm-insights)** · [live dashboard](https://rohanreddy-m.github.io/olist-churn-llm-insights/)

Which of 57,143 existing e-commerce customers will buy again, what drives it, and where the retention budget should go. Built on 99,441 real orders.

- SQL star-schema feature layer with automated leakage tests; logistic regression chosen over random forest on cross-validated PR-AUC; calibrated probabilities; SHAP drivers
- Top decile beats random targeting **2.3×** in-time and **1.7×** on a later period the model never saw
- A/B test sized on the real segment before running anything; 20 dated entries in a decision log
- Claude API drafts the stakeholder read-out, and code checks every figure it cites

**[Automated weekly sales report](https://github.com/RohanReddy-M/weekly-report-automation)** · SQLite to a two-page PDF with week-on-week trends, z-score anomaly flags and an audit trail of every cleaning step, in about 5 seconds.

---

## ObserveOps

**[github.com/RohanReddy-M/observeops](https://github.com/RohanReddy-M/observeops)** · [run it locally](https://github.com/RohanReddy-M/observeops#run-it-locally) · deployed to AWS once to verify it (Oct 2026), torn down afterwards

A learning project about how a system fails and how it gets watched: four Python services behind nginx, monitoring on a separate server, AWS built with Terraform, and a GitHub Actions pipeline with OIDC, health checks and automatic rollback. When a service fails:

1. Prometheus marks its alert firing after about 74 seconds (measured once on AWS; a one-minute `for:` window on purpose, so a blip that heals itself does not page)
2. AlertManager routes it to Slack and to an alert assistant
3. The assistant reads the service's recent error logs from Loki and asks a hosted model for a hypothesis and one read-only next check, posted to Slack labelled unverified, for a person to act on

**Cloud infrastructure:** Terraform (VPC, private subnets, EC2, ALB, DynamoDB, Lambda, EventBridge, SSM, CloudWatch alarms) · IMDSv2 · one IAM role per server · OIDC for CI/CD (no stored AWS keys)

**Delivery:** GitHub Actions · Docker · nginx · tests for the services, the alert rules, the dashboard queries and the deploy and teardown scripts

**Observability:** Prometheus · Grafana (5 dashboards) · Loki · AlertManager · Tempo · OpenTelemetry · SLOs with burn-rate alerts

**AI layer:** LangGraph/FAISS retrieval over the project's runbooks · Groq · CloudTrail security alerts through EventBridge and Lambda

**Written, not yet run on a real cluster:** Kubernetes manifests and an Argo CD layout

---

## Stack

`Python` `SQL` `pandas` `scikit-learn` `SHAP` `statistics` `A/B testing`  
`AWS` `Terraform` `Docker` `GitHub Actions` `FastAPI` `Flask`  
`Prometheus` `Grafana` `Loki` `AlertManager` `OpenTelemetry` `LangGraph` `FAISS` `nginx`

---

machireddy23@gmail.com
