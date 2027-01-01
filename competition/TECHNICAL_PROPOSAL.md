# FILO Asset Sentinel — Technical Proposal (Draft)

> Status: working draft for team review. It is not an official Huawei form. Replace placeholders and align this document with the official Jordan competition template before submission.

## 1. Project summary

FILO Asset Sentinel is an industrial asset monitoring and predictive-maintenance platform. It combines equipment telemetry, anomaly detection, failure-risk estimation, maintenance workflows and an operator-facing AI assistant. The goal is to help maintenance teams distinguish likely equipment degradation from missing or abnormal telemetry, prioritize inspections and make maintenance decisions with clearer evidence.

## 2. Problem and application value

Industrial sites operate fleets of generators, pumps, compressors and other equipment. Failures can cause downtime, costly emergency maintenance and safety risks. A telemetry gap can also be mistaken for equipment failure, leading to unnecessary dispatches. FILO aims to bring asset health, incident context and maintenance actions into one workflow.

Target users include plant operators, maintenance planners and reliability engineers. The initial demonstrator uses simulated equipment telemetry; it is a prototype and not yet validated on a live industrial site.

## 3. Proposed solution

1. Generate or ingest asset telemetry.
2. Normalize and validate sensor readings.
3. Detect abnormal behavior and estimate component / failure risk.
4. Forecast degradation where sufficient history exists.
5. Correlate equipment evidence with connectivity context when available.
6. Present asset health, incidents and recommended maintenance actions.
7. Keep an operator in control of consequential maintenance decisions.

## 4. Innovation

The intended differentiator is the combination of:
- asset-condition analytics and telemetry/connectivity diagnosis in one workflow;
- a closed-loop path from anomaly evidence to incident investigation and work-order handling;
- an operator-facing agent that explains evidence and proposed actions;
- a simulation environment that makes scenarios reproducible for evaluation.

These are design claims to validate, not claims of proven industrial impact. The team should demonstrate the difference against a simple threshold-only baseline and report measured results.

## 5. Technical architecture

### Existing implementation

- Frontend: React + TypeScript + Vite.
- API: Python + FastAPI.
- ML: Scikit-learn-based fault classification and forecasting components, with fallback logic.
- Agent: deterministic rule-based path and optional LLM path.
- Data: simulated telemetry and CSV datasets.
- External connectivity context: Nokia CAMARA / Network as Code integration.

### Huawei technology integration — target state

The team intends to evaluate an appropriate Huawei AI/cloud service, such as ModelArts and/or MindSpore, subject to availability in the team's Huawei Cloud account, regional service support, competition topic requirements and the organizer's guidance. The integration is not considered complete until the acceptance criteria in `HUAWEI_CLOUD_INTEGRATION_PLAN.md` are met.

Do not list MindSpore, ModelArts, Ascend or Huawei Cloud as technologies already used in the deployed system until there is evidence of actual use. In a submission, separate "implemented" technologies from "planned" technologies.

## 6. Dataset and processing

The current prototype uses generated/simulated equipment data and CSV history. Before submission, document:
- exact dataset files and their source;
- whether each file is synthetic, public, licensed or collected;
- asset types, feature names, units and sampling interval;
- missing-value handling, outlier treatment and normalization;
- train / validation / test split strategy, including prevention of temporal leakage;
- class distribution and any imbalance handling;
- data privacy and licensing review.

No synthetic dataset should be described as field data. Do not imply that simulation results establish real-world generalization.

## 7. Model development and evaluation

The project should compare the current model against transparent baselines, for example:
- fixed engineering thresholds;
- a simple statistical anomaly detector;
- the current Scikit-learn model;
- the Huawei-hosted or Huawei-trained model, once implemented.

Report task-appropriate metrics:
- classification: precision, recall, F1, confusion matrix and per-class support;
- anomaly detection: precision/recall at a stated operating threshold and false-alarm rate;
- forecasting: MAE / RMSE on a chronological holdout set;
- operations: time to identify a scenario, unnecessary dispatches avoided in simulation, and alert-to-work-order traceability.

All numbers must include the dataset version, split, code revision, threshold and command used to reproduce them. Do not invent target results.

## 8. Deployment and security

The current demo can be run using the repository's documented local / container setup. A Huawei Cloud deployment is a future milestone until verified. Store credentials only in the hosting platform's secret manager or environment variables; never commit API keys, passwords, tokens or personal data.

## 9. Limitations and risks

- Current equipment data is simulated.
- Model performance on real industrial telemetry is not established.
- Huawei service integration and deployment are not yet verified.
- Optional LLM behavior may vary by provider and model.
- Recommendations are decision support and require human review.
- Connectivity-provider integration is distinct from Huawei AI integration.

## 10. Roadmap

1. Restore omitted preview assets and verify clean installation.
2. Run the existing test suite and frontend build.
3. Freeze a reproducible baseline and record metrics.
4. Connect an eligible Huawei service in a non-production environment.
5. Run identical evaluation data through baseline and Huawei-backed paths.
6. Record inference logs, latency, errors and cost/resource usage.
7. Produce the final technical report, slides and demo video.
