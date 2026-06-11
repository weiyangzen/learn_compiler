# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/styles.scss

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/styles.scss`
Purpose: styles the full RecordTraceV2 UI, including menu, probes, widgets, overview cards, session tables, and cmdline/import sections. Important symbols/config: `.pf-record-page`, `.pf-probe`, `.pf-config-selector`, `.pf-preset-card`, `.preflight-checks-table`, slider/toggle/textarea layout blocks, and imported partial `views/import_config`. Dependencies/integration: assumes DOM/class structure emitted by the page/widget components and shared theme variables/mixins. Risks/study notes: visual state depends on correct CSS class names from components, so issues like `PreflightCheckRenderer.renderIcon()` class inversion will show up here; the stylesheet mixes `color_hover` and `color-hover`, so function naming consistency is worth checking in the theme layer.
