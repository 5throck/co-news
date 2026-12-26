---
sync_version: 1
content_hash: c8bdafec1c18a60fe9fd2e43fe0ccc9cffd99535fa5d4e6aafca41543895f6d8
---

# co-news

> **Language**: **English** · [한국어](README_ko.md)
> **Status**: ⚠️ Beta — v0.1.0
> Business/finance journalism variant for economics reporters covering listed companies — synthesizes regulator financial disclosures (DART via the k-dart skill under the KR country profile in docs/countries/) and commercial-law research (k-law under KR) into fact-checked, naturally human-written articles (output language follows project i18n settings; the KR profile defaults to ko) with financial infographics for readers including listed-company IR staff, CFOs/executives, and PE/VC/bank finance professionals.

## Overview

Business/finance journalism variant for economics reporters covering listed companies — synthesizes regulator financial disclosures (DART via the k-dart skill under the KR country profile in docs/countries/) and commercial-law research (k-law under KR) into fact-checked, naturally human-written articles (output language follows project i18n settings; the KR profile defaults to ko) with financial infographics for readers including listed-company IR staff, CFOs/executives, and PE/VC/bank finance professionals. See docs/context.md for full architecture and standards.

## Quick Start

This is a beta variant of the workspace template. It inherits from `templates/common` and includes variant-specific customizations.

### For Claude Code users:

See `CLAUDE.md` for detailed instructions.

### For Gemini CLI users:

See `GEMINI.md` for detailed instructions.

## Team Mission

**Mission:** Business/finance journalism variant for economics reporters covering listed companies — synthesizes regulator financial disclosures (DART via the k-dart skill under the KR country profile in docs/countries/) and commercial-law research (k-law under KR) into fact-checked, naturally human-written articles (output language follows project i18n settings; the KR profile defaults to ko) with financial infographics for readers including listed-company IR staff, CFOs/executives, and PE/VC/bank finance professionals.

## Meet the AI Team

Your partners consist of specialized agents, each with a distinct role. The **Project Manager (PM)** is your single point of entry—they orchestrate the rest of the team.

| Agent | Role | Tier | Model |
|-------|------|------|-------|
| **PM** | Project Manager — workflow orchestration, dispatch, quality gates | medium | inherit |
| **fact-checker** | Fact-checker — the newsroom's citation gatekeeper; 2+ independent sources per material claim, blocks handoff until the ledger is clean | medium | inherit |
| **financial-analyst** | Financial analyst — runs the k-dart skill against DART filings (KR country profile) to produce article-ready narrative briefs, not valuation models | medium | inherit |
| **legal-researcher** | Legal researcher — runs the k-law skill against the National Law Information Center (Commercial Act / precedents / administrative rules) to produce legal-context briefs | medium | inherit |
| **reporter** | Reporter — drafts the headline, lead, and body strictly from the verified citation ledger and the analyst/researcher briefs | medium | inherit |
| **style-editor** | Style editor — runs the AI-tell reduction pass and house-style conformance pass, then re-verifies every figure against the ledger | medium | inherit |
| **visual-editor** | Visual editor — turns the narrative brief into inline SVG figures (waterfall, timeline, bar/line) with correct Korean unit formatting | medium | inherit |
| **i18n-specialist** | Owns locale configuration, locale-specific formatting, and text layout guidance | medium | inherit |

## Skills and Capabilities

### Newsroom skills (variant-specific)

| Skill | Purpose |
|-------|---------|
| **source-verification-ledger** | Fact-checker's verification discipline — every material claim traceable to 2+ independently verifiable sources before publish |
| **financial-narrative-brief** | Converts raw k-dart DART data into an article-ready narrative brief (headline number, YoY/QoQ delta, context, disclosure citation) |
| **financial-journalism-style** | House-style conventions for Korean business/finance journalism (economic-daily tone + IB/PE capital-markets tone) |
| **style-lint-checklist** | Pre-publication lint pass encoding the style guide's top rules as pass/fail items; meaning-distortion findings block |
| **ai-tell-reduction** | Reduces "AI-tell" patterns in generated prose so articles read as naturally human-written (Korean-primary; lighter general mode for other languages) |
| **financial-infographic-svg** | Turns a narrative brief's structured data into inline SVG figures for complex financial concepts |

### KR public-data skills (region-scoped)

Used under the KR country profile in `docs/countries/`:

- **k-dart** — FSS DART OpenAPI: corporate disclosures, financial statements, major reports
- **k-law** — Korea Ministry of Government Legislation OpenAPI: statutes, precedents, ordinances
- **k-ecos** — Bank of Korea ECOS: macro-financial statistics
- **k-kosis** — KOSIS: national statistics tables
- **k-krx** — KRX Data Marketplace: KOSPI/KOSDAQ market and stock data
- **k-opendata** — Public Data Portal (data.go.kr) gateway for government datasets

### Fleet skills (inherited from templates/common)

Lifecycle gates (sync, gateguard, ci-triage, decision-record, evidence-ledger), i18n suite (i18n-audit/formatting/layout/locale-config), design suite (design-foundation, token-usage-lint, accessibility-audit), documentation suite (documentation-writing, api-documentation, handbook), and PM operations (meeting-facilitation, team-builder, agent/skill/script lifecycle managers). The authoritative registry with versions and owners is [`skills/SKILLS.md`](skills/SKILLS.md).

## Automation and Scripts

Roughly 75 registered TypeScript scripts, executed with Bun (`bun scripts/<name>.ts`). The authoritative registry is [`scripts/SCRIPTS.md`](scripts/SCRIPTS.md). Highlights:

- `scripts/audit.ts` — the governance audit gate run by CI
- `scripts/dev-sync.ts` — the `/sync` pipeline (lifecycle, audit, publish, commit, PR)
- `scripts/test-runner.ts` — unit/integration/scenario test suites (drives CI)
- `scripts/verify-readme-sync.ts` — README.md ↔ README_ko.md translation-hash parity gate
- `scripts/generate-skill-graph.ts` / `verify-skill-graph.ts` — inter-skill relation graph ([docs/skill-graph.md](docs/skill-graph.md))
- `scripts/agent-create.ts` … `agent-verify.ts`, `scripts/dispatch.ts` — team assembly and dispatch helpers

## Testing and CI

CI (`.github/workflows/ci.yml`) runs on PRs and pushes to `main`, plus manual `workflow_dispatch`:

| Job | What it runs |
|-----|--------------|
| Documentation Audit | `bun scripts/audit.ts` |
| Dependency Audit | vulnerability audit + `external-deps.json` manifest gate |
| Secret Scan | gitleaks |
| Unit Tests | `bun scripts/test-runner.ts all`, with an OS-matrix leg (`unit-tests-os`) |

Superseded pull-request runs are cancelled automatically; pushes to `main` are never cancelled. Locally: `bun run test:unit`, `bun run test` (integration), `bun run test:e2e` (scenarios), `bun run test:full`. Test files are discovered from `scripts/tests/*.test.ts` and workspace suite globs (see `scripts/test-runner.ts`).

## Documentation Map

| Path | Contents |
|------|----------|
| `docs/context.md` | SSOT architecture, standards, and workflow (+ `co-news.context.md` variant context) |
| `docs/countries/`, `docs/country-profiles.md` | Country profiles (KR: k-* skill wiring and locale defaults) |
| `docs/phase-definitions.md` | Newsroom workflow phases (analysis → drafting → style → publish) |
| `docs/corrections-workflow.md` | Post-publication corrections process |
| `docs/financial-journalism-style-guide.md` | Full house-style guide |
| `docs/procedure-schema-spec.md`, `docs/wire-format.md` | Procedure schema and data wire-format specs |
| `docs/skill-graph.md` / `.json` | Inter-skill relations (ADR-0060) |
| `docs/user-guide.md` (+ `_ko`) | Usage guide |
| `docs/decisions/`, `docs/designs/`, `docs/governance/`, `docs/lifecycle/`, `docs/specs/`, `docs/standards/` | Governance and design artifacts |
| `docs/VERSION_MANIFEST.md` | Declared SSOT for skills/scripts versions |

## What's New (2026-11)

- **Template sync v0.31.0** (2026-11-27) — 34 files delivered from the fleet template engine.
- **Template sync v0.30.0** (2026-11-18) — 287-file delivery wave.
- **Template sync v0.27.0** (2026-11-01) — 30 files.
- **CI hardening** — manual `workflow_dispatch` parity (2026-10-31) and automatic cancellation of superseded PR runs (fleet test baseline design 2026-11-24 §4.9).
- **k-dart 2.1.x** (2026-10-07) — corp_code fallback chain with cross-validation, financial-statement integrity checks, disclosure search presets, shared fetch gate (concurrency/backoff/daily budget).
- **k-kosis skill promoted** (2026-10-07) — Korean national statistics, registered in `skills/SKILLS.md`.

## How to Collaborate

Working with us is structured to maximize quality and prevent collisions. Here is our standard workflow:

### A. The PM Gateway

Always start your requests by talking to the **PM**. Do not invoke specialist agents directly. The PM will analyze your request and bring in the right experts.

### B. Standard Workflow Phases

1. **Team Assembly:** The PM creates specialized agents/skills if required.
2. **Triage:** The PM classifies the request; dispatches read-only agents in parallel.
3. **Analysis:** The PM synthesizes findings into requirements + acceptance criteria.
4. **Design:** An architect produces an implementation plan + ADR.
5. **Implementation:** Specialists implement; the PM loops up to 3× on failures.
6. **Finalization:** The PM logs decisions; runs `/sync`; opens a PR.

### C. Available Commands

Our daily operations are driven by slash commands (registered as Skills by Claude Code and Gemini CLI):

- `/sync "feat: ..."` — Full pipeline: memlog → changelog → audit → commit → PR.
- `/changelog "..."` — Add an entry to `CHANGELOG.md`.
- `/memlog "summary"` — Append a summary to today's session log.
- `/meeting` — retired 2026-09-26; invoke the `meeting-facilitation` skill explicitly for a structured, inline multi-agent discussion.

## Variant Type

**Type**: collaboration

This variant focuses on General work, research, documentation, and project coordination.

> **⚠️ Beta variant** — not for production use.

- **Client Engagements**: 0/2 (see variant governance rules)
- **Beta Duration**: 0/2 months
- **Additional Checks**: Pending

See `scripts/helpers/variant-governance-rules.ts` for promotion criteria.

---

*Last Updated: 2026-12-27*

<!-- COMMON-DISCLAIMER:START sha256=e6f3ca246d9f -->
### Responsibility and Disclaimer

The workspace template used here is a tool. Its outputs support decisions. They are not professional advice.

The individual or company that adopts the template is responsible for:

- how the template and its outputs are used
- how data is collected, stored, processed and shared
- compliance with applicable laws and regulations
- the permits and licenses that its activities need
- every decision made with or without its outputs

Warranty and liability terms are in the LICENSE file.
<!-- COMMON-DISCLAIMER:END -->
