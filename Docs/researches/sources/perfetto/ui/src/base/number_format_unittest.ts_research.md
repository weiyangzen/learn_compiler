# Research: sources/perfetto/ui/src/base/number_format_unittest.ts

Source group: `group-007574-be96ee2cfd3b`
Grouped report: `Docs/researches/groups/group-007574-be96ee2cfd3b_research.md`

## `sources/perfetto/ui/src/base/number_format_unittest.ts`
Purpose: locks the formatter contract across engineering notation, unit-aware formatting, aliases, and fallback paths. Important coverage: threshold behavior around prefix ranges, no-unit output, bytes without sub-byte prefixes, seconds without `Ms/Gs`, and unknown-unit appending. Risks/study notes: tests intentionally encode current textual conventions, including uppercase `K` and decimal byte units, so UI string changes will be high-churn.
