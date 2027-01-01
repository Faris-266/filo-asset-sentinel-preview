# Evidence and Reproducibility Checklist

## Evidence register

Maintain a dated evidence folder (for example `competition/evidence/`) containing:
- commit SHA and release tag;
- Python and Node versions;
- dependency lockfiles;
- dataset manifest with checksums and provenance;
- exact training and evaluation commands;
- train / validation / test split definition;
- model artifact hashes and model version;
- metrics JSON and confusion matrix;
- inference logs with provider/model/latency and secrets redacted;
- screenshots or short screen recordings of the actual application;
- Huawei Cloud console evidence only after the team's own service is configured.

## Evaluation protocol

1. Freeze a dataset version and document whether it is synthetic or real.
2. Split chronologically where time-series data is involved; do not randomly mix future observations into training.
3. Keep the test set untouched until final evaluation.
4. Compare with at least one transparent baseline.
5. Report precision, recall, F1, per-class support and confusion matrix for classification.
6. Report MAE / RMSE for forecasting on a chronological holdout.
7. Record false alarms and missed events at the chosen threshold.
8. Repeat experiments where randomness exists and report variability.
9. Record code SHA, model SHA, parameters, seed and command for every result.

## Results table template

| Experiment | Dataset/version | Provider/model | Split | Metric | Result | Evidence |
|---|---|---|---|---|---:|---|
| Baseline | [fill] | Threshold baseline | [fill] | F1 / MAE | [fill] | [link] |
| Existing model | [fill] | Local Scikit-learn | [fill] | F1 / MAE | [fill] | [link] |
| Huawei model | [fill] | Exact Huawei service/model | [fill] | F1 / MAE | [fill] | [link] |

Do not leave placeholders in the final submission. Do not invent or extrapolate metrics.

## Reproduction checklist

- [ ] Clone the preview repository.
- [ ] Restore the omitted large data and binary model assets listed in `PREVIEW_IMPORT_NOTES.md`.
- [ ] Create local environment from the documented dependency files.
- [ ] Run backend tests.
- [ ] Run frontend typecheck/build.
- [ ] Start the application using the documented command.
- [ ] Run a fixed simulation scenario.
- [ ] Run the evaluation script and compare output with committed evidence.
- [ ] Verify no secrets are committed.

## Current known preview limitation

The initial GitHub import omitted some large/binary assets, including telemetry history, image assets and serialized model files. Until restored and verified, this repository is a source preview, not a fully reproducible release.
