# Research: sources/sysprof/src/sysprof/sysprof-samples-section.c

Source group: `group-007641-0a9515b954d7`
Grouped report: `Docs/researches/groups/group-007641-0a9515b954d7_research.md`

## `sources/sysprof/src/sysprof/sysprof-samples-section.c`
Purpose: UI section for sample analysis views, switching between weighted callgraph and flamegraph displays.
Important symbols/configuration: Template-bound children `callgraph_view`, `flamegraph`, `stack`; readable properties `utility-traceables` and `utility-summary` proxy to the currently relevant child view; `format_number()` is a template callback for localized integer formatting.
Dependencies/integration: Depends heavily on Adwaita/GTK templates and multiple Sysprof chart/view types; `g_type_ensure()` preloads template-referenced types.
Risks/study notes: `utility-summary` intentionally returns nothing when flamegraph is visible; behavior depends on widget ancestry checks against `AdwViewStack` visible child.
