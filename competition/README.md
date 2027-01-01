# Huawei ICT Competition 2026–2027 — FILO preparation pack

This folder prepares FILO Asset Sentinel for the Innovation Competition / AI Innovation Track. It is a working preparation pack, not an official Huawei submission template. Replace it with the official Jordan submission templates and instructions when the national organizer provides them.

## Current project baseline

- Product: FILO Asset Sentinel — predictive maintenance and operational diagnosis for industrial assets.
- Backend: Python / FastAPI.
- Frontend: React, TypeScript and Vite.
- Current ML: Scikit-learn models and forecasting, with a rule-based fallback.
- Agent: rule-based by default; optional Pydantic AI / Groq configuration exists in the source.
- Data: simulator and CSV historical data. Treat all simulated data and metrics as simulated; do not present them as field-validated industrial results.
- Nokia CAMARA / Network as Code integration exists separately from Huawei services.

## Competition-critical gap

The current source does not demonstrate a live Huawei Cloud ModelArts / MindSpore / Ascend deployment. The Huawei adapter must remain clearly labelled as planned or experimental until a real Huawei account, supported service, endpoint, credentials stored as secrets, successful inference logs and reproducible benchmark evidence exist.

## Submission package checklist

- [ ] Official Entry Information Form completed using the organizer's current template.
- [ ] Official presentation template completed, if requested.
- [ ] Technical proposal: problem, value, innovation, architecture, dataset, preprocessing, model training, inference, deployment, limitations and results.
- [ ] Complete source code and dependency / reproduction instructions.
- [ ] Dataset description, provenance, license and simulation disclosure.
- [ ] Model artifacts, training logs, inference logs and evaluation scripts where applicable.
- [ ] Measured baseline vs proposed-system comparison, with test split and methodology.
- [ ] Demonstration video showing the real running product and its limitations honestly.
- [ ] Open-source repository link / screenshot if requested by the competition organizer.
- [ ] Team eligibility, team composition and supervisor confirmed with Huawei Jordan.
- [ ] All claims, charts and screenshots checked against reproducible evidence.

## Files in this folder

- `TECHNICAL_PROPOSAL.md`: draft technical proposal.
- `HUAWEI_CLOUD_INTEGRATION_PLAN.md`: integration plan and acceptance criteria.
- `DEMO_AND_PITCH.md`: demo script and presentation outline.
- `EVIDENCE_AND_REPRODUCIBILITY.md`: metrics, evidence and reproducibility checklist.

## Submission integrity

Never claim that a Huawei service, cloud deployment, dataset, benchmark, field trial or accuracy result exists unless it has been completed and can be independently reproduced. Use placeholders for unknown team details and replace all placeholders before submission.
