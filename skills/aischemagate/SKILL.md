---
name: aischemagate
title: AISchemaGate
description: Zero-signup structured JSON output validation for an agent or model, backed by the AISchemaGate hosted API, with a client-side repair loop that feeds violations back to the model for a corrected answer. Use when a user asks to validate, constrain, repair, or gate an LLM's or agent's JSON output, tool call arguments, or tool results against a schema or contract before forwarding them.
license: MIT
author: NightMoose, Inc.
type: community
---

# AISchemaGate

AISchemaGate is the same validation engine as DataContractGate, run on
outbound model output instead of inbound events: `POST /egress/{contract_id}`
checks one JSON object or an array of them against a YAML contract and
returns only the conforming payload. Everything below talks to
`https://api.datacontractgate.com` over plain HTTPS. There is nothing to
install, and the repair loop runs entirely on the caller's side using the
caller's own model — this skill never calls a model on the user's behalf.

## 0. Reuse an existing key

If `CONTRACTGATE_API_KEY` is already set, use it as the `X-Api-Key` header
and skip to step 2. Never print the key value, and never write it into a
source file, commit, or log — keep it in an environment variable or a
gitignored `.env` file.

## 1. Mint a sandbox key (zero signup)

Tell the user this creates a sandbox organization and a working credential on
the hosted service before calling it. No account and no auth header needed:

```bash
curl -sS -X POST https://api.datacontractgate.com/v1/sandbox/key
```

A `201` response includes `api_key` (shown once), `org_id`, `expires_at` (48
hours out), `limits`
(`requests_per_second: 2, burst: 5, events_per_day: 500, max_contracts: 3`),
and `allowed_endpoints`. Store the key in `CONTRACTGATE_API_KEY` and send it
as the `X-Api-Key` header — `Authorization: Bearer` is rejected with `401`.
Minting is capped at 3 calls per source IP per rolling 24 hours (`429`
`sandbox_rate_limited` past that).

## 2. Define the output contract

Write a YAML contract describing the JSON shape the model must produce. For
example, a contract for a model that must emit a support-ticket
classification:

```yaml
version: "1.0"
name: "ticket-classification"
ontology:
  entities:
    - name: category
      type: string
      required: true
      enum: ["payment_issue", "bug_report", "feature_request", "other"]
    - name: priority
      type: string
      required: true
      enum: ["low", "medium", "high"]
    - name: summary
      type: string
      required: true
```

Optionally sanity-check it with no key before deploying:

```bash
curl -sS -X POST https://api.datacontractgate.com/public/playground/validate \
  -H "Content-Type: application/json" \
  -d '{"yaml_content": "<the YAML above>", "event": {"category": "bug_report", "priority": "high", "summary": "Export crashes on large files"}}'
```

`200` means the YAML compiled (`passed` and `disposition` describe the
sample event itself); `422` means the YAML is invalid; `413` means the body
is over 64 KiB; `429` is the per-IP limit (1 request/second, burst 8).

## 3. Deploy the contract

```bash
curl -sS -X POST https://api.datacontractgate.com/contracts/deploy \
  -H "X-Api-Key: YOUR_SANDBOX_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "ticket-classification", "yaml_content": "<the YAML above>"}'
```

`201` returns `contract_id`, `version_id`, `name`, `version`, and
`deprecated_count`. `400` invalid YAML, `401` bad key, `402` contract cap
reached, `409` name and version already exist (bump `version:` and redeploy).

## 4. Validate the model's output, then repair on failure

Send the model's raw JSON output to `/egress/{contract_id}` with
`disposition=fail` so that any violation returns `422` instead of silently
dropping fields:

```bash
curl -sS -X POST "https://api.datacontractgate.com/egress/CONTRACT_ID?disposition=fail" \
  -H "X-Api-Key: YOUR_SANDBOX_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "bug_report", "priority": "urgent", "summary": "Export crashes"}'
```

- `200`: the output passed. Forward the response body's `payload` — the
  cleaned record — not the model's original text.
- `422`: the output failed. Read `outcomes[].violations` (each has `index`,
  `passed`, `violations`, `action`).
- `400`, `401`, `403` (sandbox key off its allowlist), `413` (body over 1
  MB), `429` as above.

On `422`, build a follow-up prompt for the model that includes its previous
JSON output and the specific violations, and ask for a corrected JSON object
that fixes exactly those fields. Send the corrected output back through the
same `/egress/{contract_id}?disposition=fail` call. Retry at most 2-3 times.
If it still fails after that, stop: do not forward the invalid output to
whatever consumes it, and instead report the last set of violations to the
user (and optionally inspect `GET /quarantine?contract_id=CONTRACT_ID` for a
record of what was rejected). This whole repair loop runs on the client side
— the calling agent re-prompts its own model; the gateway only validates.

## Sandbox limits (honest numbers)

- Expires 48 hours after it is minted.
- Up to 3 contracts per sandbox org, 3 versions per contract.
- Up to 500 validation events per day.
- Rate limited to 2 requests/second, burst 5.
- At most 3 sandbox keys minted per source IP per rolling 24 hours.
- Only the routes in `allowed_endpoints` accept a sandbox key.

For continued use past these limits, a human signs up at
`https://app.datacontractgate.com/auth/signup` and issues a permanent key
from Account -> API keys.

## Errors

| Status | Meaning | Where |
|---|---|---|
| 400 | Malformed or empty body | deploy, egress |
| 401 | Missing, wrong-header, or expired key | deploy, egress, quarantine |
| 402 | Contract cap reached (3 contracts per sandbox org, 3 versions per contract) | deploy |
| 403 | Sandbox key called a route outside `allowed_endpoints` | any authenticated route |
| 409 | That contract name and version already exist; bump `version:` | deploy |
| 413 | Body over 1 MB (egress) or 64 KiB (playground) | egress, playground |
| 422 | Every record failed, or any record failed with `disposition=fail`, or the YAML is invalid | egress, playground |
| 429 | Rate limit, daily event cap, or sandbox mint cap hit | sandbox/key, egress |

## Limitations

The repair loop depends entirely on the calling agent's own model following
the corrected instructions — this skill supplies the violations and the
retry policy, not the model call itself. The sandbox key is a temporary,
rate-limited, capped credential for wiring up an integration quickly, not for
production traffic. One model output is one record: a single bad JSON object
returns `422` on its own, not `207`.
