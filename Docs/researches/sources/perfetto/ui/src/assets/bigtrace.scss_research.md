# Research: sources/perfetto/ui/src/assets/bigtrace.scss

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/bigtrace.scss`
- Purpose: BigTrace-specific styling layer on top of shared theme/common assets, covering settings, layout, editor tabs, history, results, and stdlib-table UI.
- Important symbols/config: imports `typefaces` and `common`; uses a dedicated `.pf-bt-` prefix to avoid collisions; many classes encode layout invariants such as `height: 100%`, `min-height: 0`, and `display: contents` for route persistence.
- Dependencies/integration: tightly coupled to shared component class names like `.pf-tabs`, `.pf-split-panel`, `.pf-data-grid`, `.pf-checkbox`, and `.pf-query-history__item`; expects CSS custom properties from shared theme tokens.
- Risks/study notes: relies on modern selectors/features including `:has()` and `@container`; several comments document fragile layout chains where breaking one ancestor height/min-height rule would collapse editors or grids.
