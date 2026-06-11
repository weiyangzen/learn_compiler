# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/toggle.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/toggle.ts`
Purpose: boolean `ProbeSetting` wrapper around the shared `Switch` widget. Important symbols: `Toggle`, `ToggleAttrs`, `_enabled`, `setEnabled()`, and `render()`. Dependencies/integration: used throughout probe pages for optional flags. Risks/study notes: unlike `Slider`/`Textarea`, this widget does not expose a disabled state in its attrs, so callers cannot directly gray it out through the wrapper.
