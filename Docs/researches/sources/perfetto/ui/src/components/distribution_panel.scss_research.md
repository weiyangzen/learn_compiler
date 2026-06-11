# Research: sources/perfetto/ui/src/components/distribution_panel.scss

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/distribution_panel.scss`
- Purpose: styles the reusable histogram/stat summary and the two-pane distribution panel layout.
- Important symbols/configuration: `.pf-distribution-summary`, `.pf-distribution-panel`, gated placeholder overlay classes, inline slice-distribution link/scope picker styles, section-title help icon styling.
- Dependencies/integration: assumes `DetailsShell` fill-height layout and a `DataGrid` pane that needs its own scrolling.
- Risks/study notes: uses `:has(...)` to suppress shell scrolling when embedding the panel, so browser support for that selector matters.
