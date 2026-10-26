## Upgrade delivery

Auto-composed from `.claude/last-upgrade-delivery.json` at delivery time — this body describes exactly the merged content.

- Variant: co-news
- Template: 0.20.1 → 0.20.1
- Delivered: 31 file(s) at 2026-10-26T17:32:27.493Z

### Delivery footprint

- scripts/ — 10 file(s)
- agents/ — 6 file(s)
- skills/ — 3 file(s)
- .agents/ — 2 file(s)
- .claude/ — 2 file(s)
- .codex/ — 2 file(s)
- .gemini/ — 2 file(s)
- .hermes/ — 2 file(s)
- docs/ — 1 file(s)
- (root) — 1 file(s)

_Full inventory: `.claude/last-upgrade-delivery.json` (dev-sync Step 3.9 auto-E5 diff attribution)._

### ADR-0102 agent tier delivery

Agent frontmatter normalized to the scalar `tier:` form (ADR-0102) across delivered `agents/*.md`, with version bumps to match the 0.20.1 template tree. Unblocks the upgrade-project landing pipeline (upstream U-20261027-001).
