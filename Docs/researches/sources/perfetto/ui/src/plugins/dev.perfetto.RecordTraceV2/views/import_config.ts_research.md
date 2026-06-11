# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/views/import_config.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/views/import_config.ts`
Purpose: modal content for importing a trace config from file or pasted textproto. Important symbols: `ImportConfigDialog`, `ImportConfigDialogAttrs`, and helper `importFile()`. Dependencies/integration: used by the overview page’s Import card; returns updated text through `onUpdate`. Risks/study notes: file selection cancellation is reduced to `errResult('No file selected')` but the caller ignores that case; there is no file-type filtering or size validation.
