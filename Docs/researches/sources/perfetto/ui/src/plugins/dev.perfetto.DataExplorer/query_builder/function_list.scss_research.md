# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list.scss

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list.scss`
- Purpose: styling for the SQL function selection/configuration UI.
- Important symbols/configuration: modal width (`600px`), scroll container, function card/header/module/signature/description classes, selected-function styling layer, and function argument/error styles.
- Dependencies/integration: meant to pair with `function_list.ts` and likely a function-selection modal/wizard elsewhere.
- Risks: some colors use `--surface-variant`/`--primary`/`--error` variables rather than the newer `--pf-color-*` naming, so theme consistency depends on both variable sets existing.
- Study notes: selected-card styling is layered under `@layer pf-widgets` to override generic card styles.
