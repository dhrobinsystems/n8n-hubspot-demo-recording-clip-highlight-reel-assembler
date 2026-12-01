# Sample Output (`DRY_RUN=true` Preview)

Below is a sanitized sample output produced by `Build Dry-Run Preview Report` and `Assemble Final Execution Report` when running a test payload with `DRY_RUN=true`.

## Execution Report JSON

```json
{
  "status": "COMPLETED",
  "dryRun": true,
  "callId": "zzz_TEST_CALL_101",
  "dealId": "zzz_TEST_DEAL_001",
  "transcriptFingerprint": "9c4e8a1b7d2f04e61a3b5c7d",
  "painPointsExtracted": 2,
  "competitorsDetected": 1,
  "chaptersGenerated": 3,
  "noteBody": "=== ASYNC EXEC DEAL REVIEW: Technical Architecture & Pricing Review ===\nCall ID: zzz_TEST_CALL_101 | Provider: gong | Fingerprint: 9c4e8a1b7d2f04e61a3b5c7d\nAccount: zzz_TEST_Account_Inc | Deal ID: zzz_TEST_DEAL_001\nFull Recording: [https://recordings.example.invalid/calls/zzz_TEST_CALL_101](https://recordings.example.invalid/calls/zzz_TEST_CALL_101)\n\n--- BUYER PAIN POINTS ---\n- (Operational Friction & Latency) Jordan Taylor (VP Eng): Our current pipeline has manual bottlenecks and slow sync latency during peak launches. ([https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=125s](https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=125s))\n- (Governance & Audit Risk) Jordan Taylor (VP Eng): We evaluated CompetitorAlpha last month, but their audit trail and governance controls fell short. ([https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=410s](https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=410s))\n\n--- COMPETITOR MENTIONS ---\n- CompetitorAlpha (Jordan Taylor (VP Eng)): We evaluated CompetitorAlpha last month, but their audit trail and governance controls fell short. ([https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=410s](https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=410s))\n\n--- SHAREABLE HIGHLIGHT CHAPTERS ---\n- [02:05 - 03:15] Pain Point: Operational Friction & Latency (02:05 - 03:15): Our current pipeline has manual bottlenecks and slow sync latency during peak launches. (Clip: [https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=125s](https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=125s))\n- [06:50 - 07:55] Competitor Comparison (06:50 - 07:55): We evaluated CompetitorAlpha last month, but their audit trail and governance controls fell short. (Clip: [https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=410s](https://recordings.example.invalid/calls/zzz_TEST_CALL_101?t=410s))",
  "lastOutputKeys": [
    "status",
    "mode",
    "callId",
    "dealId",
    "transcriptFingerprint",
    "painPointCount",
    "competitorCount",
    "chapterCount",
    "previewDealUpdatePayload",
    "previewNoteBody",
    "timestamp"
  ],
  "completedAt": "2026-12-01T08:30:00.000Z"
}