# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list_unittest.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/function_list_unittest.ts`
- Purpose: logic-focused tests for function filtering/search concepts used by `FunctionList`.
- Important symbols/configuration: helpers to create mock `SqlFunction`, `SqlModule`, and `SqlModules`.
- Locked behaviors: private functions are excluded, name/description/argument-name searching finds expected matches, and tag filtering uses AND semantics.
- Risks: these are not component-render tests; they replicate simplified filtering logic rather than invoking `FunctionList` directly, so UI/search implementation can drift from tests.
- Study notes: mock modules use tags like `time`, `android`, `formatting`, showing intended tag taxonomy for module-level discovery.
