# Preview import notes

This repository is an isolated preview copy of the FILO Asset Sentinel source.

## Import status

- Imported application source, tests, configuration, frontend source, documentation, small dataset files and branding assets.
- Restored the compact serialized model files `ml/model.pkl` and `ml/forecast_model.pkl`.
- Still not imported:
  - `data/telemetry_history.csv` (large historical telemetry file)
  - `ml/component_model.pkl` (large serialized component model)

The preview is **not yet a fully verified runnable deployment**. The backend CI currently fails at the trained-model availability assertion because required model assets are incomplete. The frontend typecheck and build passed in the latest completed workflow. Restore the two remaining files, then rerun backend CI. The original repository and production Render service were not modified.

## Next steps

1. Restore the two remaining assets.
2. Rerun the backend test suite and frontend checks.
3. Implement the Huawei integration behind an opt-in configuration flag.
4. Validate with a real Huawei Cloud endpoint before claiming native ModelArts/MindSpore integration.
