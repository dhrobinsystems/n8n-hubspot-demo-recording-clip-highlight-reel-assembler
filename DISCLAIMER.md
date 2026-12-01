# Disclaimer & Liability Limitation

## 1. Educational & Architectural Demonstration Purpose
This repository (`n8n-hubspot-demo-recording-clip-highlight-reel-assembler`) is provided for educational, reference, and architectural demonstration purposes only. Workflows, configurations, code snippets, and sample outputs are supplied on an "AS IS" and "AS AVAILABLE" basis without warranties of any kind, whether express, implied, or statutory, including warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## 2. No Liability
To the maximum extent permitted by applicable law, the author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, punitive, or consequential damages arising out of or relating to the use, inability to use, modification, or deployment of this workflow or documentation. This includes, without limitation, loss of revenue, loss of business opportunity, corrupted or overwritten CRM records, missed or delayed follow-ups, unintended notifications, or service disruptions.

## 3. CRM Data, Transcript Processing & Alerting Risks
Automated call-transcript extraction and CRM synchronization carry operational risks:
- **Heuristic or Keyword Extraction Limits:** Pattern and rule matching can misclassify statements, miss nuanced buyer objections, or flag irrelevant mentions if thresholds or patterns are not tuned to your sales motion.
- **CRM Overwrites & Association Errors:** Incorrect HubSpot Deal IDs, missing custom properties, or misconfigured API scopes can overwrite deal summary fields, attach notes to unintended records, or fail silently on partial updates.
- **Duplicate Side Effects & Rate Limits:** High call volume, webhook retries, or aggressive polling intervals can consume API rate limits or generate noisy notifications in messaging channels.
- **Always Test Safely First:** Keep `DRY_RUN=true` enabled during initial setup and validate against non-production or synthetic test records before enabling live CRM writes or Slack alerts.

## 4. Compliance & User Responsibility
You are solely responsible for:
- Reviewing and testing all logic, mappings, environment variables, and permissions in a safe staging environment before connecting to production data.
- Complying with all applicable laws, regulations, and contractual obligations, including data-protection and privacy laws (such as GDPR, CCPA, and CASL), call-recording consent and disclosure requirements, workplace or sales-representative monitoring laws, and third-party terms of service (including Gong, Fathom, HubSpot, Slack, and n8n).
- Securing credentials, tokens, webhooks, and transcript data in accordance with your organization's security standards.