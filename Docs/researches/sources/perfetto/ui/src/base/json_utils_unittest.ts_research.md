# Research: sources/perfetto/ui/src/base/json_utils_unittest.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/json_utils_unittest.ts`
- Purpose: minimal verification of bigint-safe JSON stringification.
- Important coverage: bigint field becomes a quoted string.
- Dependencies: `stringifyJsonWithBigints`.
- Integration role: protects the core serialization promise of the helper.
- Risks: no tests for pretty-print spacing or `parseJsonWithBigints`.
- Study notes: expected output is compact JSON.
