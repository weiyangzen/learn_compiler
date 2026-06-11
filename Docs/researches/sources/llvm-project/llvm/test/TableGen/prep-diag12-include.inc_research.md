# Research: sources/llvm-project/llvm/test/TableGen/prep-diag12-include.inc

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/prep-diag12-include.inc`
Purpose: include fragment with `#ifdef ENABLED` followed by `#else` and EOF. It is slightly different from diag11 because the unmatched state includes a consumed `#else`. Risks/study notes: exercises a second include-boundary EOF path.
