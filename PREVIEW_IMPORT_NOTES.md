# Preview import notes

This repository is an isolated preview copy of FILO Asset Sentinel.

## Import and build status

- Imported application source, tests, configuration, frontend source, documentation, small dataset files and branding assets.
- The compact serialized diagnostic and forecast models are present.
- The large component model and continuous telemetry history are not stored as Git blobs because they can be regenerated deterministically from the included source and dataset.
- The preview CI and Docker build now generate `data/telemetry_history.csv` using `data/history_builder.py --seed 7`, then run `python ml/train.py` to regenerate all three model artifacts.

This keeps the generated synthetic data reproducible and avoids committing multi-megabyte generated artifacts. It also means the backend workflow and container build take longer. The synthetic nature of this data must be disclosed in the competition submission.

## Verification

- Frontend typecheck/build passed in the latest completed run.
- Backend CI is being re-run after adding deterministic data/model generation. Check the Actions tab for the latest result before treating the preview as verified.
- A passing CI run is not evidence of real-world industrial accuracy or a live Huawei Cloud integration.

The original repository and production Render service were not modified.
