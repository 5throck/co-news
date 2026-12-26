# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]
- **[2026-12-26]**: chore(upgrade): template sync v0.37.0 (19 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.37.0)

- **[2026-12-18]**: chore(upgrade): template sync v0.35.1 (23 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.35.1)

- **[2026-12-17]**: fix(hooks): dedupe Claude/Gemini hook registrations and resolve every hook script command through `${CLAUDE_PROJECT_DIR:-.}` (T-20261215-002).
- **[2026-12-16]**: chore(upgrade): template sync v0.34.0 (85 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.34.0)

- **[2026-12-06]**: chore(upgrade): template sync v0.33.0 (17 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.33.0)

- **[2026-12-06]**: chore(upgrade): template sync v0.32.2 (21 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.32.2)

- **[2026-12-01]**: **Added**: `test-suites.json` — ADR-0106 project-owned test manifest (T-20261129-007 fleet adoption sweep; PM ruling: declared = discovered today, no behavior change). Empty declared-suite set: the repo's real layout is exactly the fleet baseline (flat `scripts/tests/*.test.ts`) plus, where present, the auto-run builtin `unit` (`tests/unit`), so `bun scripts/test-runner.ts all` now provably discovers every real test and fails closed on regressions.
- **[2026-11-27]**: chore(upgrade): template sync v0.31.0 (34 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.31.0)

- **[2026-11-18]**: chore(upgrade): template sync v0.30.0 (287 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.30.0)

- **[2026-11-01]**: chore(upgrade): template sync v0.27.0 (30 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.27.0)

- **[2026-10-07]**: docs: design-foundation.md §2b — design process pipeline (principles→tokens→style guide→icons→components→patterns→screens) and design-phase gate; style-neutral (ADR-0066)
- **[2026-10-07]**: docs/_templates: design-review-checklist-template.md added
- **[2026-10-07]**: skills: k-dart 2.0.0 → 2.1.0 — corp_code fallback chain with company.json cross-validation, financial account normalization + summation integrity checks, CFS→BFS fallback, disclosure search presets, shareholder signal, source-document text extraction, shared fetch gate (concurrency/backoff/daily budget)
- **[2026-10-28]**: chore(upgrade): **retire the L0-only governance doc mirror + template delivery wave (DEC-20261028-05 phase 2).** Deleted `docs/governance/agents/pm-gateway-workflow.md` (workspace-root operational reference, retired from L1 delivery by root PR #1696; pointer links retargeted to `agents/pm.md` anchors). Same wave: `execution-plan-templates.md` fork header refresh, HERMES.md pointer retarget, i18n-specialist stub delivery, workspace-schema rootAllowlist cleanup, engine script updates, template-version bump, regenerated derived artifacts.

### Added

- **[2026-10-07]**: `k-kosis` skill (Korean Statistical Information Service / KOSIS OpenAPI) — promoted from `co-pitch/skills/k-kosis`, registered in `skills/SKILLS.md` (scope: common, l2_propagate).

### Changed

### Fixed

- **[2026-10-07]**: `agents/pm.md` — removed the 5-line `lifecycle:` frontmatter block (L0-only field, forbidden in L1 by `audit.ts`'s L1 pm.md check). Pre-existing defect left on main since #605; surfaced as a blocking FAIL during the co-hr promotion gate and cleared under that PR (single-root-PR pattern per #605 precedent). Restores ADR-0033 extends-pattern conformance; no other content touched.

### Removed
