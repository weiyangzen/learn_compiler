# Research: sources/llvm-project/llvm/test/DebugInfo/symbolize-shared-abbrev.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-shared-abbrev.s`
Purpose: prove multiple CUs in one object can share a single `.debug_abbrev` section, including non-identical abbrev layouts at different offsets. Important symbols are `foo` and `bar`, with two CUs referencing abbrev codes `1/2` and `3/4` respectively; integration is `llvm-symbolizer` across both address ranges. Risk: useful for LTO-like layouts where abbrev tables are reused but not trivial.
