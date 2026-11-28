# Sohaib Ali

**Founder and CEO, [Olympus Labs](https://olympuslabs.ink) | Software and AI Systems Engineer**

I build production applied AI systems, full-stack B2B platforms, AI security and inline DLP tooling, financial and CAD data pipelines, and the cloud backends under them. I check every model output in code (deterministic validation, evaluation harnesses, or human-approval review) before a person relies on it.

Based in Lahore, Pakistan. Working US, EU, and AU hours.

## Public code

| Project | What it does |
|---|---|
| **[doc-ai-eval-harness](https://github.com/SohaibAli9/doc-ai-eval-harness)** | Per-class evaluation, regression gate, LLM judge panel, and cost-aware routing on OmniDocBench. Two cheap readers plus fallback OCR on disagreement reached 80.0% formula match and 0.930 TEDS at $3.26 per 1,000 regions, matching the best single model ($11.91). |
| **[grounded-report-engine](https://github.com/SohaibAli9/grounded-report-engine)** | Deterministic-first document workbench in TypeScript (Bun), Python, and PostgreSQL. Ties every filled number to a code-verified PDF page, Excel `Sheet!Cell`, or DOCX section and blocks ungrounded values. |
| **[field-ticket-desk](https://github.com/SohaibAli9/field-ticket-desk)** | Dual-provider OCR and registry reconciliation for handwritten oilfield haul tickets in FastAPI and PostgreSQL. Held all 9 planted errors and accepted 0 wrong values without human review across 420 fields ([live demo](https://fieldtickets.olympuslabs.ink)). |
| **[contract-redline-engine](https://github.com/SohaibAli9/contract-redline-engine)** | Python engine that mines past construction contract markups and writes native Word Track Changes and PDF strikeouts under 16,000 tokens per call. |
| **[gerberview](https://github.com/SohaibAli9/gerberview)** | Browser-native Gerber PCB viewer in Rust, WebAssembly, TypeScript, and WebGL. Runs locally with no upload and no backend. |
| **[axon](https://github.com/SohaibAli9/axon)** | Self-contained edge agent for bridge VMs and air-gapped hosts using local models (Qwen3) in a single-package deploy. |
| **[pingdotgg/t3code#34621](https://github.com/pingdotgg/t3code/pull/34621)** | Merged fix that surfaces startup refusals when an agent exits before a turn starts instead of failing silently. |

## Production work

Most client systems live in private repositories. Highlights across 15+ client engagements and prior full-time engineering:

- **AI security and inline DLP:** Secret-detection and structured-PII validation rules in a JVM and Rust scanner guarding enterprise AI agents. Includes a single-pass UTF-16 JSON unescaper and reproducible precision, recall, and latency benchmarks.
- **B2B platforms:** Multi-phase Django and PostgreSQL acquisition deal-flow platform with headless SSO, nightly member sync, billing webhooks, role-gated access, and 3,800+ automated tests in CI/CD.
- **Plan and drawing pipelines:** Production FastAPI and RabbitMQ residential house-plan reader (17 of 17 rooms, 0.96% scale error, human-approval review loop) and an AWS EC2 GPU OCR pipeline across 35,000 plant engineering drawings.
- **Financial, claims, and archival extraction:** Filings and fund-distribution pipelines with source-page provenance and 131 automated validation checks, plus 27,596 scanned annual reports (1900 to 1945) extracted for accounting faculty research at the University of Tennessee, Knoxville. Also shipped a healthcare EOB pipeline for PatientStudio (5,000+ claims at ~95% field accuracy, cutting handling from 15 minutes to under 1 minute).
- **Industrial IoT (Strategic Systems International, 2023 to 2026):** Senior Software Engineer on a 13-service Azure IoT pipeline streaming 40,000+ telemetry events a second into TimescaleDB at under 100 ms latency. Led the migration of 14 .NET Framework services to containerized .NET 8 (35% lower infrastructure cost) and cut live dashboard queries from 90 seconds to 2 seconds.

## Stack

- **Languages:** Python, TypeScript, C#, SQL, Java / JVM, Rust
- **AI and data:** OpenAI, Anthropic Claude, Gemini, OCR and document parsing, evaluation harnesses, MCP, Pandas
- **Backend and frontend:** FastAPI, Django, .NET 8, React, RabbitMQ, Redis
- **Data and cloud:** PostgreSQL, TimescaleDB, pgvector, AWS (EC2 GPU, Terraform), Azure (IoT Hub, Event Hubs, Data Lake), Google Cloud Run, Docker, Linux

## Links

[Olympus Labs](https://olympuslabs.ink) · [Founder portfolio](https://olympuslabs.ink/sohaib/) · [Resume (PDF)](https://olympuslabs.ink/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/sohaibali9) · [ORCID](https://orcid.org/0009-0008-1829-9027) · [hello@olympuslabs.ink](mailto:hello@olympuslabs.ink)
