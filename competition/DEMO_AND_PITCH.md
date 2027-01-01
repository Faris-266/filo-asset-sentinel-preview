# FILO — Demo and Pitch Preparation

> Target: a concise 5–7 minute demonstration unless the Jordan organizer provides a different time limit. Rehearse to the official limit.

## Suggested presentation structure

1. **Problem (30–45 sec):** industrial assets can degrade, fail or stop reporting telemetry; operators need evidence before dispatching.
2. **Solution (45 sec):** introduce FILO Asset Sentinel and its operator workflow.
3. **Architecture (60 sec):** telemetry → validation → ML / anomaly detection → incident investigation → maintenance workflow → dashboard.
4. **Live demo (2–3 min):** show a healthy asset, introduce a simulated abnormal scenario, inspect the alert evidence, open the incident and show the maintenance recommendation / work order.
5. **AI and Huawei contribution (45–60 sec):** explain only the Huawei services that have actually been deployed and tested. If not yet integrated, describe the work as a planned milestone and do not imply it is live.
6. **Evaluation and value (45 sec):** show reproducible metrics against a baseline, with simulation clearly labelled.
7. **Roadmap and close (20 sec):** pilot validation, integration and deployment plan.

## Demo run sheet

- [ ] Start from a clean preview deployment or documented local environment.
- [ ] Confirm API health and frontend connectivity.
- [ ] Show the fleet dashboard and asset list.
- [ ] Run one deterministic simulation scenario.
- [ ] Open the resulting anomaly / incident and explain the evidence.
- [ ] Show the forecast or model output and identify which provider produced it.
- [ ] Show the maintenance workflow and human approval point.
- [ ] Show the evaluation page/report with dataset and test split.
- [ ] Keep a recorded backup video in case the network or free hosting sleeps.

## Suggested live narration

"FILO monitors industrial assets and helps an operator decide what needs attention. In this demonstration, the equipment readings are simulated so the scenario is repeatable. We introduce an abnormal condition, inspect the model's evidence, and follow the event into the maintenance workflow. The system is decision support: a human operator reviews consequential actions."

## Questions judges may ask

**What is actually innovative?** Explain the combined diagnosis, evidence traceability and closed-loop maintenance workflow. Demonstrate it against a simple threshold baseline.

**What data did you use?** State clearly which files are synthetic / simulated and describe the split and preprocessing. Do not call simulated data real plant data.

**How do you know the model works?** Present reproducible held-out results, class support, confusion matrix and baseline comparison. Explain limitations.

**Where is Huawei used?** Name the exact Huawei service, region, model and deployment only after a real successful integration. Otherwise be transparent that integration is pending.

**What happens if the network or model is unavailable?** Explain local fallback, safe error behavior and human review.

**Can it scale commercially?** Discuss multi-site deployment, integration effort, security, cost and a controlled pilot; distinguish roadmap from current capability.

## Recording checklist

- [ ] Capture the actual running application.
- [ ] Include captions or clear narration.
- [ ] Show the problem, workflow, architecture and measured evidence.
- [ ] Avoid fake dashboards, fabricated metrics or claims not backed by logs.
- [ ] Check that no credentials, personal data or private customer information appear.
- [ ] Export in the format and duration requested by the organizer.
