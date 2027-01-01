# Huawei AI / Cloud Integration Plan

## Current status

**Not yet integrated or verified against a live Huawei Cloud service.** The repository's existing ML path uses local Scikit-learn / rule-based components. A Huawei integration must be implemented and tested before the project claims Huawei technology as deployed.

## Recommended safe architecture

Keep the existing inference path as the fallback and add a provider abstraction:

`API route → inference service interface → selected provider → normalized FILO prediction`

Providers:
1. `local`: current local model / rule fallback.
2. `huawei`: an adapter calling the specific Huawei service and endpoint selected by the team.

The selected provider should be controlled by configuration, defaulting to `local`. If the Huawei endpoint is unavailable or returns an invalid response, fail safely and log the error; do not silently present a fallback result as a Huawei prediction.

## Choose the actual Huawei service first

The team and supervisor should confirm the competition topic and available Huawei Cloud credits/services. Possible candidates to investigate include:
- ModelArts for managed model training, model management and online inference, depending on regional availability.
- MindSpore for model development/training where it fits the selected hardware and service.
- Ascend / CANN only if the team has access to supported hardware/runtime and can demonstrate actual execution.

Do not assume all services are available in every region or account. Do not hard-code an endpoint format based on an example from another region or tenant.

## Configuration contract

Use environment variables / secret manager entries, not committed credentials:

- `FIL0_ML_PROVIDER=local|huawei` (use the spelling chosen by the implementation consistently).
- `HUAWEI_INFERENCE_URL`: exact HTTPS endpoint from the team's Huawei service console.
- `HUAWEI_AUTH_MODE`: authentication mechanism required by that endpoint.
- `HUAWEI_TIMEOUT_SECONDS`: bounded request timeout.
- Credentials: store in the deployment secret manager; never add them to Git.

Before enabling the Huawei provider, validate required configuration at startup and report a clear configuration error if missing.

## Adapter requirements

The adapter must:
- use HTTPS and bounded timeouts;
- send only the minimum required feature payload;
- validate request and response schemas;
- normalize Huawei output into FILO's existing prediction schema;
- preserve model name/version and request correlation ID in logs;
- handle authentication errors, rate limits, timeouts and malformed responses;
- avoid logging secrets or sensitive payloads;
- expose provider health / readiness separately from local fallback health.

## Acceptance tests before claiming integration

- [ ] Endpoint and service are created in the team's Huawei Cloud account.
- [ ] Authentication is implemented according to the actual service documentation.
- [ ] A real inference request succeeds from the preview environment.
- [ ] The response is validated and mapped to FILO's prediction contract.
- [ ] Invalid input, timeout, 401/403, 429 and 5xx are handled safely.
- [ ] Local fallback remains functional and is explicitly identified as local.
- [ ] Logs identify provider, model version, latency and outcome without secrets.
- [ ] The same held-out dataset is evaluated on local and Huawei paths.
- [ ] Results and screenshots are reproducible and included in the submission evidence.

## Important

A generic HTTP gateway, a mocked response, a local model, or an adapter skeleton is not proof of native ModelArts / MindSpore usage. The team should only claim the exact Huawei service that it actually configured and tested.
