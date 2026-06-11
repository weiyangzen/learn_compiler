# Research: sources/llvm-project/llvm/test/TableGen/Include.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/Include.td`
Purpose: tests basic `include` processing. Important symbols are `BeforeInclude`, `InInclude` via `Include.inc`, and `AfterInclude`; dependency is the local include path. Integration role: ensures TableGen parses included records in sequence without errors. Risk/study note: a minimal parser smoke test.
