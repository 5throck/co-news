## Upgrade delivery

Auto-composed from `.claude/last-upgrade-delivery.json` at delivery time — this body describes exactly the merged content.

- Variant: co-news
- Template: 0.25.0 → 0.26.0
- Delivered: 20 file(s) at 2026-10-31T15:42:05.291Z

### Delivery footprint

- scripts/ — 10 file(s)
- (root) — 5 file(s)
- docs/ — 2 file(s)
- .claude/ — 1 file(s)
- .githooks/ — 1 file(s)
- .github/ — 1 file(s)

### Decisions

- INFO: 66 / WARN: 87 / ERROR: 0

_Full inventory: `.claude/last-upgrade-delivery.json` (dev-sync Step 3.9 auto-E5 diff attribution; ERROR dispositions block auto-E5 until resolved)._

### Operator notes (canary)

- **ci.yml `workflow_dispatch`**: the project `on:` block lacked the template's manual-run trigger (fleet parity, design `docs/designs/2026-10-31-ci-workflow-dispatch-design.md`). The `MIGRATION_UNSAFE` gate was resolved with `--accept-ci-perm-diff`; `permissions: contents: read` unchanged, `PROJECT-JOBS` region preserved.
- **Registry vocabulary convergence (models.codex)**: the upgrade delivered the template's GPT-6.x prose in AGENTS.md §3.6 / CODEX.md via managed blocks, while SCHEMA_MERGE project-wins withheld the matching `docs/workspace-schema.json` `models.codex` rows (TEMPLATE_DELTA WARNs), so the model-registry gate hard-failed on prose↔registry equality. Resolved by converging `models.codex` to the template v1.8.0 values (gpt-6.1-sol / gpt-6.1-terra / gpt-6-luna) — the upgrade-visit convergence mandated by design `2026-10-31-registry-platform-vocabulary-design.md` R2.2. Byte-identical to template; no other gpt-5.6 literals touched. Tracked upstream as U-20261101-001 (SCHEMA_MERGE project-wins vs prose lockstep is structurally unreachable for every project whose registry predates the rebase — all 16 wave projects will hit this).
