---
name: datacontractgate
title: DataContractGate
description: "Zero-signup inbound data-contract enforcement against the DataContractGate hosted API: try a contract with no key, mint a 48-hour sandbox key, deploy a YAML contract, then validate, quarantine, or reject inbound events. Use when a user asks to validate, enforce, or gate inbound events, webhooks, CSV exports, or pipeline records against a schema or data contract before they reach a warehouse, lakehouse, or downstream system."
license: MIT
author: NightMoose, Inc.
type: community
---

# DataContractGate

DataContractGate is a hosted gateway that checks inbound events against a YAML
data contract (field types, patterns, enums, ranges, required fields) and
passes, quarantines, or rejects each one. Everything below talks to
`https://api.datacontractgate.com` over plain HTTPS. There is nothing to
install and no local process to run.

## 0. Reuse an existing key

If the environment variable `CONTRACTGATE_API_KEY` is already set, use that
value as the `X-Api-Key` header and skip straight to step 3. Never print the
key value back to the user, and never write it into a source file, commit, or
log. Store it only in an environment variable or a gitignored `.env` file.

## 1. Try a contract with no key (optional)

Before touching any credential, you can validate one sample event against a
draft contract with no authentication at all. Nothing is stored.

```bash
curl -sS -X POST https://api.datacontractgate.com/public/playground/validate \
  -H "Content-Type: application/json" \
  -d '{
    "yaml_content": "version: \"1.0\"\nname: \"order-events\"\nontology:\n  entities:\n    - name: order_id\n      type: string\n      required: true\n      pattern: \"^ord_[A-Za-z0-9]+$\"\n    - name: amount\n      type: integer\n      required: true\n      min: 0\n",
    "event": {"order_id": "ord_123", "amount": 4200}
  }'
```

The response is `200` whenever the YAML compiles, even if the event fails.
Read `passed` (boolean) and `disposition` (`pass`, `quarantine`, or `drop`); a
failing event still comes back `200` with a `violations` list. A `422` means
the YAML itself is invalid. A `413` means the body is over 64 KiB. A `429`
means the per-source-IP limit (1 request/second, burst 8) was hit. Ready-made
contracts to fork are available with no key at `GET /public-contracts` and
`GET /public-contracts/{slug}/yaml`.

## 2. Mint a sandbox key (zero signup)

Tell the user that this step creates a new sandbox organization and a working
credential on the hosted service — not a purely local operation — before
calling it. Minting needs no account and no auth header:

```bash
curl -sS -X POST https://api.datacontractgate.com/v1/sandbox/key
```

A `201` response includes `api_key` (shown once — save it immediately),
`org_id`, `expires_at` (48 hours out), `limits`
(`requests_per_second: 2, burst: 5, events_per_day: 500, max_contracts: 3`),
and `allowed_endpoints`. Store the key in `CONTRACTGATE_API_KEY` and use it as
the `X-Api-Key` header value on every call below. Sending it as
`Authorization: Bearer` instead is rejected with `401`. Minting is capped at 3
calls per source IP per rolling 24 hours (`429` `sandbox_rate_limited` past
that).

## 3. Write and deploy a contract

A minimal order-events contract, verified live against the API:

```yaml
version: "1.0"
name: "order-events"
ontology:
  entities:
    - name: order_id
      type: string
      required: true
      pattern: "^ord_[A-Za-z0-9]+$"
    - name: amount
      type: integer
      required: true
      min: 0
    - name: currency
      type: string
      required: true
      enum: ["usd", "eur", "gbp"]
    - name: email
      type: string
      required: false
      format: email
```

`required` defaults to `true` when omitted. `type` is one of `string`,
`integer`, `float` (alias `number`), `boolean`, `object`, `array`, `any`,
`date`, `timestamp`. Deploy it:

```bash
curl -sS -X POST https://api.datacontractgate.com/contracts/deploy \
  -H "X-Api-Key: YOUR_SANDBOX_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "order-events", "yaml_content": "version: \"1.0\"\nname: \"order-events\"\nontology:\n  entities:\n    - name: order_id\n      type: string\n      required: true\n      pattern: \"^ord_[A-Za-z0-9]+$\"\n    - name: amount\n      type: integer\n      required: true\n      min: 0\n"}'
```

A `201` returns `contract_id`, `version_id`, `name`, `version`, and
`deprecated_count`. Save `contract_id` for the next step. To replace an
existing version, bump `version:` in the YAML and deploy again.

## 4. Validate inbound events

```bash
curl -sS -X POST https://api.datacontractgate.com/v1/ingest/CONTRACT_ID \
  -H "X-Api-Key: YOUR_SANDBOX_KEY" \
  -H "Content-Type: application/json" \
  -d '{"order_id": "ord_123", "amount": 4200, "currency": "usd"}'
```

The body can be one JSON object, a JSON array, or NDJSON; add
`?dry_run=true` to validate without storing anything. `200` means every event
in the batch passed. `207` means a mixed batch — some passed, some did not.
`422` means every event in the batch failed. The response carries `total`,
`passed`, `failed`, `quarantined`, `resolved_version`, and `results` with
per-event `violations`.

## 5. Inspect quarantined events

```bash
curl -sS -G https://api.datacontractgate.com/quarantine \
  -H "X-Api-Key: YOUR_SANDBOX_KEY" \
  --data-urlencode "contract_id=CONTRACT_ID" \
  --data-urlencode "limit=20"
```

Each row carries `violation_details` (`field`, `kind`, `expected`),
`status`, and `quarantined_at`. On a sandbox key the raw event body is
redacted (`raw_event` is `null`, `payload_redacted` is `true`); the violation
details are still useful for fixing the contract or the producer.

## Sandbox limits (honest numbers)

- Expires 48 hours after it is minted.
- Up to 3 contracts per sandbox org, 3 versions per contract.
- Up to 500 validation events per day.
- Rate limited to 2 requests/second, burst 5.
- At most 3 sandbox keys minted per source IP per rolling 24 hours.
- Only the routes in `allowed_endpoints` accept a sandbox key; everything
  else returns `403`.

For continued use past these limits, a human signs up at
`https://app.datacontractgate.com/auth/signup` and issues a permanent key from
Account -> API keys.

## Errors

| Status | Meaning | Where |
|---|---|---|
| 400 | Malformed or empty body | deploy, ingest |
| 401 | Missing, wrong-header, or expired key | deploy, ingest, quarantine |
| 402 | Contract cap reached (3 contracts per sandbox org, 3 versions per contract) | deploy |
| 403 | Sandbox key called a route outside `allowed_endpoints` | any authenticated route |
| 409 | That contract name and version already exist; bump `version:` | deploy |
| 413 | Body too large (10 MB batch / 1 MB event on ingest, 64 KiB on playground) | ingest, playground |
| 422 | Every event in the batch failed, or the YAML itself is invalid | ingest, playground |
| 429 | Rate limit, daily event cap, or sandbox mint cap hit | sandbox/key, ingest |

## Limitations

The sandbox key is a temporary credential meant for wiring up an integration
quickly, not for production traffic — it is time-limited, rate-limited, and
capped on contracts and daily events. It only works against the hosted API at
`https://api.datacontractgate.com`; it does not run anything locally and does
not touch any file outside of whatever the calling agent chooses to write
(for example, a contract YAML file or an environment variable holding the
key).
