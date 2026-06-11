# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_issues_unittest.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_issues_unittest.ts`
- Purpose: unit tests for issue presence, title formatting, clearing behavior, and execution-error persistence.
- Important coverage: all individual issue types, mixed formatting, `clear()` vs `clearExecutionError()`, lifecycle/integration-like state transitions.
- Dependencies: `NodeIssues`.
- Integration role: locks in the distinction between validation errors and persistent execution errors.
- Risks: tests assert newline-sensitive formatting, so small presentation changes would break them.
- Study notes: no direct coverage for `setValidationError`.
