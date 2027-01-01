# Preview import notes

This repository is an isolated preview copy of the FILO Asset Sentinel source.

## Import status

- Imported application source, tests, configuration, frontend source, documentation, and small dataset files from the source repository.
- The following large/binary assets were not imported by the connector in this pass:
  - `data/telemetry_history.csv`
  - `docs/brand/filo-logo.png`
  - `frontend/public/favicon-180.png`
  - `frontend/public/favicon-32.png`
  - `frontend/public/favicon-512.png`
  - `frontend/public/logo.png`
  - `ml/component_model.pkl`
  - `ml/forecast_model.pkl`
  - `ml/model.pkl`

The preview is therefore **not yet a verified runnable deployment**. Restore these assets from the original repository before evaluating model-backed behavior or deploying the preview. The original repository and production Render service were not modified.

## Next steps

1. Restore the omitted assets.
2. Run backend and frontend checks.
3. Add the Huawei integration behind an opt-in configuration flag.
4. Validate with a Huawei Cloud endpoint before claiming native ModelArts/MindSpore integration.
