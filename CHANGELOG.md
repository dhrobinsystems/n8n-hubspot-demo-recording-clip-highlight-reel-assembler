# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- Initial n8n workflow (`workflow.json`) supporting scheduled polling (`15m`) and webhook ingestion (`POST /webhook/demo-call-highlight-reel`) for call transcripts.
- Input normalization and validation stage handling structured transcript arrays, raw transcript text, and sample fallback data.
- Extraction logic for timestamped buyer pain points, competitor mentions, and highlight chapters with deep-linked recording URLs (`?t=<seconds>s`).
- SHA-256 transcript fingerprint deduplication using workflow static data to prevent duplicate CRM writes.
- Safety gate defaulting to `DRY_RUN=true` with a preview report path prior to HubSpot Deal property updates, associated HubSpot Note creation, and optional Slack digest notifications.
- Full engineering documentation in `README.md`, standalone `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and sanitized sample output in `examples/sample-output.md`.