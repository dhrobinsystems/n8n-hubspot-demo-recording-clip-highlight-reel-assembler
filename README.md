# n8n HubSpot Demo Recording Clip Highlight Reel Assembler

Extracts key buyer pain-point timestamps and competitor mentions from Gong or Fathom call transcripts, generates shareable chapter summaries, and attaches them to the HubSpot Deal for async executive deal reviews.

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Sales leaders and deal desk reviewers rarely have 45 to 60 minutes to watch full discovery or product demo calls, yet raw call transcripts lack structured deal context. Manually scanning transcripts for buyer friction, alternative vendors, and deep-linkable timestamps slows down executive deal reviews and leads to inconsistent CRM documentation.

This workflow automates structured highlight extraction while enforcing strict operational guardrails:

| Engineering Concern | Problem Without Guardrails | Solution in This Workflow |
| :--- | :--- | :--- |
| **Reliability** | Transient CRM or Slack API hiccups can drop deal updates or executive review notes mid-run. | HTTP request nodes configure explicit retry attempts and backoff delays, paired with `continueErrorOutput` branches that route partial outcomes into telemetry reporting rather than crashing silently. |
| **Idempotency** | Retried webhooks or overlapping 15-minute polling intervals can create duplicate HubSpot notes or re-trigger alerts for the same transcript. | Computes a deterministic SHA-256 `transcriptFingerprint` across call metadata and transcript segments, checking workflow static state before mutating external records. |
| **Safety Gates** | Unverified payloads or misconfigured environment variables can overwrite live HubSpot Deal properties or spam internal channels. | Defaults `DRY_RUN=true` at runtime, validates required deal and transcript fields before extraction, and keeps Slack digests opt-in via `ENABLE_SLACK_DIGEST=false`. |
| **Observability** | Black-box automations make it hard to tell whether a call produced zero matches, was skipped as a duplicate, or failed validation. | Emits structured execution reports containing counts of pain points, competitor mentions, and chapters, along with explicit status codes (`DRY_RUN_SKIPPED`, `SKIPPED_DUPLICATE`, `VALIDATION_FAILED`, `COMPLETED`). |
| **Schema & Data Integrity** | Gong, Fathom, custom webhook callers, and plain-text transcripts vary widely in field names and timestamp units. | Normalizes heterogeneous inputs into a canonical `transcriptSegments` schema with formatted timestamps (`MM:SS` or `HH:MM:SS`) and deep-linked clip URLs (`?t=<seconds>s`). |
| **Failure Modes** | Empty transcripts, missing HubSpot Deal IDs, or malformed webhook envelopes can cause downstream expression errors. | `Validate Transcript & Deal Payload` evaluates explicit conditions and routes invalid items to `Record Validation Failure or Duplicate Skip` with clear error messages. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Schedule Call Poll (15m)] ----+
                               +--> [Load Runtime Config & Safety Flags]
[Call Recording Webhook] ------+                 |
                                                 v
                                  [Normalize Call & Transcript Input]
                                                 |
                                                 v
                                 [Validate Transcript & Deal Payload]
                                                 |
                                          [Is Payload Valid?]
                                           /               \
                                        (Yes)             (No)
                                         /                   \
                                        v                     v
                       [Extract Pain Points, Competitors &   [Record Validation Failure
                        Chapters]                             or Duplicate Skip]
                                        |
                                        v
                        [Check Idempotency & Format Deal Brief]
                                        |
                               [Is New Transcript Fingerprint?]
                                /                            \
                             (Yes)                          (No)
                              /                                \
                             v                                  v
                 [Safety Gate: DRY_RUN Enabled?]        [Record Validation Failure
                  /                           \          or Duplicate Skip]
             (True)                         (False)
               /                               \
              v                                 v
 [Build Dry-Run Preview Report]     [HubSpot: Update Deal Highlight Summary]
              |                                 |
              |                                 v
              |                     [HubSpot: Create & Associate Review Note]
              |                                 |
              |                            [Slack Digest Enabled?]
              |                              /               \
              |                           (Yes)             (No)
              |                            /                   \
              |                           v                     |
              |                 [Slack: Post Exec Review Digest] |
              |                            \                   /
              +------------------------------+-----------------+
                                             |
                                             v
                               [Assemble Final Execution Report]
```

### Mermaid Diagram

```mermaid
flowchart TD
    A["Schedule Call Poll 15m"] --> C["Load Runtime Config and Safety Flags"]
    B["Call Recording Webhook Trigger"] --> C
    C --> D["Normalize Call and Transcript Input"]
    D --> E["Validate Transcript and Deal Payload"]
    E --> F{"Is Payload Valid?"}
    F -- "Yes" --> G["Extract Pain Points, Competitors and Chapters"]
    F -- "No" --> P["Record Validation Failure or Duplicate Skip"]
    G --> H["Check Idempotency and Format Deal Brief"]
    H --> I{"Is New Transcript Fingerprint?"}
    I -- "Yes" --> J{"Safety Gate DRY_RUN Enabled?"}
    I -- "No" --> P
    J -- "Yes" --> K["Build Dry-Run Preview Report"]
    J -- "No" --> L["HubSpot Update Deal Highlight Summary"]
    L --> M["HubSpot Create and Associate Review Note"]
    M --> N{"Slack Digest Enabled?"}
    N -- "Yes" --> O["Slack Post Exec Review Digest"]
    N -- "No" --> Q["Assemble Final Execution Report"]
    O --> Q
    K --> Q
```

### Stage-by-Stage Node Breakdown

1. **Triggers (`Schedule Call Poll (15m)` & `Call Recording Webhook Trigger`)**
   - Supports scheduled periodic polling every 15 minutes as well as real-time event ingestion via `POST /webhook/demo-call-highlight-reel`.
   - Both paths feed into a single configuration stage so scheduled runs and webhook runs share identical safety defaults.
2. **Config & Safety Normalization (`Load Runtime Config & Safety Flags` & `Normalize Call & Transcript Input`)**
   - Reads environment variables with safe fallbacks, enforcing `DRY_RUN=true` unless `DRY_RUN` is explicitly set to `'false'`.
   - Normalizes Gong, Fathom, or custom JSON payloads (and raw `transcriptText` strings) into standardized segments containing `speaker`, `role`, `startSec`, `endSec`, and `text`. Falls back to a deterministic sample transcript when invoked manually with no transcript body.
   - Generates a 24-character SHA-256 `transcriptFingerprint` for deduplication.
3. **Validation & Routing (`Validate Transcript & Deal Payload` & `Is Payload Valid?`)**
   - Verifies that `callId`, `dealId`, `provider`, and `transcriptSegments` are present and valid.
   - Routes invalid items to `Record Validation Failure or Duplicate Skip` instead of failing mid-extraction.
4. **Extraction & Chapter Assembly (`Extract Pain Points, Competitors & Chapters`)**
   - Scans segments for buyer pain-point patterns (operational friction/latency, cost/ROI pressure, governance/audit risk) and competitor mentions.
   - Filters matches against `MIN_EXTRACTION_CONFIDENCE` and caps chapters at `MAX_CHAPTERS_PER_CALL`.
   - Builds timestamped clip links (`<recordingUrl>?t=<startSec>s`) for async executive review.
5. **Idempotency & Formatting (`Check Idempotency & Format Deal Brief` & `Is New Transcript Fingerprint?`)**
   - Checks workflow static state (`processedFingerprints`) to prevent duplicate writes for identical transcript fingerprints.
   - Formats a structured executive brief for the HubSpot Note body and prepares the `properties` payload for the HubSpot Deal PATCH call.
6. **Safety Gate & External Mutations (`Safety Gate: DRY_RUN Enabled?`, `Build Dry-Run Preview Report`, `HubSpot: Update Deal Highlight Summary`, `HubSpot: Create & Associate Review Note`, `Slack Digest Enabled?`, `Slack: Post Exec Review Digest`)**
   - When `DRY_RUN=true`, bypasses all HubSpot and Slack mutations and emits a preview report (`DRY_RUN_SKIPPED`).
   - When `DRY_RUN=false`, updates target HubSpot Deal properties, creates an associated HubSpot Note (`associationTypeId: 214` for Deal-to-Note), and optionally posts a concise digest to Slack when `ENABLE_SLACK_DIGEST=true`.
7. **Telemetry & Reporting (`Assemble Final Execution Report` & `Record Validation Failure or Duplicate Skip`)**
   - Consolidates counts, IDs, fingerprint metadata, and completion timestamps into a consistent output object.

## Prerequisites & Required Scopes / Credentials

### n8n & Runtime Requirements
- **n8n Version:** Self-hosted or cloud n8n supporting `n8n-nodes-base` code v2, scheduleTrigger v1.2, webhook v2, if v2, set v3.4, and httpRequest v4.2 (`executionOrder: "v1"`).
- **Custom HubSpot Deal Properties:** Create the following custom properties on the **Deal** object in HubSpot before enabling live mode (`DRY_RUN=false`):
  - `last_call_highlight_reel_url` (Single-line text or URL)
  - `last_call_pain_points_summary` (Multi-line text)
  - `last_call_competitors_mentioned` (Single-line text)
  - `last_call_highlight_fingerprint` (Single-line text)

### Required API Scopes & Credentials
- **HubSpot Private App Token (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`):**
  - `crm.objects.deals.read` and `crm.objects.deals.write`
  - `crm.objects.notes.write` (and standard CRM object association permissions for deal-to-note associations)
- **Slack Bot Token (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID` — optional, only when `ENABLE_SLACK_DIGEST=true`):**
  - `chat:write` and `chat:write.public` (or invite the bot to private `SLACK_REVIEW_CHANNEL`)

### Pre-Run Checklist
- [ ] Confirm `DRY_RUN=true` in `.env` or n8n environment variables before your first test run.
- [ ] Confirm `ENABLE_SLACK_DIGEST=false` until you verify HubSpot output on a sandbox or synthetic test deal (`zzz_TEST_DEAL_001`).
- [ ] Confirm custom HubSpot Deal properties exist so `PATCH /crm/v3/objects/deals/{dealId}` does not reject unknown property names.
- [ ] Rotate any test tokens and store credentials inside n8n credentials or a password vault such as 1Password.

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Dry-Run Verification (`DRY_RUN=true`)
1. Copy `.env.example` to `.env` and keep `DRY_RUN=true` and `ENABLE_SLACK_DIGEST=false`.
2. Import `workflow.json` into your n8n instance (`Workflows -> Import from File`).
3. Replace placeholder credential references (`YOUR_HUBSPOT_CREDENTIAL_ID` / `YOUR_SLACK_CREDENTIAL_ID`) with your n8n credential entries.
4. Click **Test workflow** in n8n to run with the built-in sample transcript and synthetic `zzz_TEST_DEAL_001` deal ID. Verify that `Build Dry-Run Preview Report` returns `status: "DRY_RUN_SKIPPED"` and zero external writes occur.

### Stage 2: Webhook Payload Test in Dry-Run Mode
Send a test POST payload to your n8n webhook endpoint while `DRY_RUN=true`:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/demo-call-highlight-reel" \
  -H "Content-Type: application/json" \
  -d '{
    "callId": "zzz_TEST_CALL_101",
    "provider": "gong",
    "hubspotDealId": "zzz_TEST_DEAL_001",
    "dealName": "zzz_TEST_Expansion_Deal",
    "accountName": "zzz_TEST_Account_Inc",
    "callTitle": "Technical Architecture & Pricing Review",
    "recordingUrl": "https://recordings.example.invalid/calls/zzz_TEST_CALL_101",
    "callDate": "2026-12-01T10:00:00Z",
    "transcript": [
      {
        "speaker": "Jordan Taylor (VP Eng)",
        "role": "Buyer",
        "startSec": 125,
        "endSec": 195,
        "text": "Our current pipeline has manual bottlenecks and slow sync latency during peak launches."
      },
      {
        "speaker": "Jordan Taylor (VP Eng)",
        "role": "Buyer",
        "startSec": 410,
        "endSec": 475,
        "text": "We evaluated CompetitorAlpha last month, but their audit trail and governance controls fell short."
      }
    ]
  }'
```

### Stage 3: Controlled Live Cutover (`DRY_RUN=false`)
1. Point `DEFAULT_HUBSPOT_DEAL_ID` or your incoming webhook payload to a dedicated test/staging HubSpot Deal.
2. Set `DRY_RUN=false` in your environment configuration and activate the workflow.
3. Send one unique test call payload and confirm:
   - The target HubSpot Deal properties update cleanly.
   - A new HubSpot Note is created and associated with the Deal.
   - Re-sending the exact same payload results in `SKIPPED_DUPLICATE` rather than creating a second note.
4. Once verified, optionally set `ENABLE_SLACK_DIGEST=true` with a dedicated review channel (`YOUR_SLACK_CHANNEL_NAME`).

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `DRY_RUN` | `boolean` | `true` | Blocks external HubSpot PATCH/POST and Slack mutations when `true`; outputs `DRY_RUN_SKIPPED` preview. Must be `'false'` to execute live writes. |
| `TRANSCRIPT_PROVIDER` | `string` | `'gong'` | Default transcript source label (`gong`, `fathom`, `custom`, `zoom`) when omitted from the incoming payload. |
| `DEFAULT_HUBSPOT_DEAL_ID` | `string` | `'zzz_TEST_DEAL_001'` | Fallback target HubSpot Deal ID used when `hubspotDealId` or `dealId` is absent in the payload. |
| `MIN_EXTRACTION_CONFIDENCE` | `number` | `0.7` | Confidence floor (`0.0`–`1.0`) required to keep extracted pain points and competitor mentions. |
| `MAX_CHAPTERS_PER_CALL` | `number` | `8` | Upper bound on the number of chapter entries generated per call transcript. |
| `LOOKBACK_MINUTES` | `number` | `60` | Lookback window in minutes computed during normalization (`sinceIso`) for scheduled polling runs. |
| `ENABLE_SLACK_DIGEST` | `boolean` | `false` | Controls whether a concise summary message is posted to Slack after HubSpot updates succeed. |
| `SLACK_REVIEW_CHANNEL` | `string` | `'YOUR_SLACK_CHANNEL_NAME'` | Target Slack channel name or ID used when `ENABLE_SLACK_DIGEST=true`. |
| `MAX_API_RETRIES` | `number` | `3` | Maximum retry attempts configured for external HTTP calls. |
| `RETRY_BASE_DELAY_MS` | `number` | `1200` | Base retry wait time in milliseconds (`1500ms` configured on HubSpot HTTP nodes; `1000ms` on Slack). |

## Data / Payload / Field / Assertion Reference

### Normalized Segment Schema

Each item in `transcriptSegments` is normalized to the following structure:

```json
{
  "index": 1,
  "speaker": "Alex Rivera (VP Ops)",
  "role": "Buyer",
  "startSec": 142,
  "endSec": 218,
  "text": "Our current CRM routing breaks whenever inbound leads spike after webinars, and manual handoffs delay follow-up by almost six hours."
}
```

### HubSpot Deal Property Mapping

| Workflow Field | Target HubSpot Deal Property | Format / Notes |
| :--- | :--- | :--- |
| `recordingUrl` | `last_call_highlight_reel_url` | Full call recording URL; individual highlights append `?t=<startSec>s`. |
| `painLines.slice(0, 1000)` | `last_call_pain_points_summary` | Newline-delimited pain-point bullets truncated to 1,000 characters for safe property storage. |
| `competitorMentions` (deduped) | `last_call_competitors_mentioned` | Comma-separated unique competitor names or `'None'`. |
| `transcriptFingerprint` | `last_call_highlight_fingerprint` | 24-character SHA-256 hex digest identifying the processed call transcript. |

### Key Workflow Assertions
- **Validity Assertion:** `isValid === true` requires non-empty `callId`, non-empty `dealId`, at least one `transcriptSegments` entry, and a supported `provider`.
- **Idempotency Assertion:** `alreadyProcessed === false` ensures a given `transcriptFingerprint` is processed once per workflow static-data state.
- **Dry-Run Assertion:** `DRY_RUN === true` guarantees zero `PATCH /crm/v3/objects/deals/*`, `POST /crm/v3/objects/notes`, or `POST /api/chat.postMessage` requests are executed.

## Error Handling, Rate Limits & Edge Cases

- **HTTP 429 (Rate Limits) & 5xx Transient Errors:** HubSpot and Slack HTTP nodes are configured with automatic retries and wait intervals (`1500ms` on HubSpot, `1000ms` on Slack). If retries are exhausted, `onError: "continueErrorOutput"` routes execution to `Assemble Final Execution Report` so run state can be inspected without aborting the workflow engine.
- **Partial Failures:** If the Deal PATCH succeeds but the Note POST encounters an error (or Slack fails), the workflow captures the last output state in `Assemble Final Execution Report`. Operators can inspect the `transcriptFingerprint` and re-run after clearing the fingerprint from static data if a full retry is needed.
- **Empty or Malformed Inputs:** Missing `callId`, missing `dealId`, or an empty `transcript` array fails `Validate Transcript & Deal Payload` and records `VALIDATION_FAILED` along with the exact validation error list.
- **Concurrency & Duplicate Delivery:** When two webhooks arrive concurrently with identical content, `Check Idempotency & Format Deal Brief` records the fingerprint in `$getWorkflowStaticData('global')` and marks subsequent occurrences as `alreadyProcessed: true` (`SKIPPED_DUPLICATE`).
- **Rollback & Cleanup:** Because `DRY_RUN` defaults to `true`, accidental runs do not modify CRM data. If live test records were written to a HubSpot Deal, delete the test Note in HubSpot, restore or clear the test Deal properties, and remove synthetic test entries before production use.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Workflow finishes with `DRY_RUN_SKIPPED` and no HubSpot changes appear | `DRY_RUN` is still `true` (the safe default). | Set `DRY_RUN=false` in your environment variables or runtime config once staging tests pass. |
| Output shows `VALIDATION_FAILED` with `"Missing target HubSpot dealId"` | Neither `hubspotDealId`, `dealId`, nor `DEFAULT_HUBSPOT_DEAL_ID` was supplied. | Pass `hubspotDealId` in the webhook payload or set `DEFAULT_HUBSPOT_DEAL_ID` in `.env`. |
| Output shows `SKIPPED_DUPLICATE` on a modified call | The call ID stayed the same, or the transcript segments matched an earlier SHA-256 fingerprint. | Verify transcript changes or clear stale keys in workflow static data during testing. |
| HubSpot Deal PATCH returns a 400 property error | One or more `last_call_*` custom properties do not exist on the HubSpot Deal object or lack write scope. | Create the custom Deal properties in HubSpot and verify `crm.objects.deals.write` scope on your Private App token. |
| Slack digest is not posted when `DRY_RUN=false` | `ENABLE_SLACK_DIGEST` defaults to `false`, or the bot is not in `SLACK_REVIEW_CHANNEL`. | Set `ENABLE_SLACK_DIGEST=true`, verify `SLACK_REVIEW_CHANNEL`, and ensure the Slack credential has `chat:write` scope. |

## Repository Layout

```text
n8n-hubspot-demo-recording-clip-highlight-reel-assembler/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── workflow.json
└── examples/
    └── sample-output.md
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-demo-recording-clip-highlight-reel-assembler`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
