# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/textarea.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/textarea.ts`
Purpose: simple textarea-based `ProbeSetting` with optional docs link. Important symbols: `Textarea`, `TextareaAttrs`, `_text`, `setText()`, and `render()`. Dependencies/integration: used for process/category/event lists across probe pages; serializes directly as a string. Risks/study notes: updates are bound to `onchange`, so changes propagate on blur/commit rather than per keystroke.
