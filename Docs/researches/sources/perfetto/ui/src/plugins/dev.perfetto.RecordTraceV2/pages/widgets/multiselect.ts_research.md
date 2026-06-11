# Research: sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/multiselect.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.RecordTraceV2/pages/widgets/multiselect.ts`
Purpose: wraps the shared `MultiSelect` widget in a `ProbeSetting` with typed values and serialization. Important symbols: `TypedMultiselect<T>`, `_selectedKeys`, `selectedKeys()`, `selectedValues()`, `serialize()`, and `deserialize()`. Dependencies/integration: used by probe pages to store UI selections in session state and to surface changes through `ProbeSetting.render()`. Risks/study notes: deserialization is keyed around string state, so backward-compat matching by underlying value only works cleanly when `T` is string-like; ordering of `selectedValues()` follows `options` map iteration, not selection order.
