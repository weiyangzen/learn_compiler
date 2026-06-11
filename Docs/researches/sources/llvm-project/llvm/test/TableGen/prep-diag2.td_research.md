# Research: sources/llvm-project/llvm/test/TableGen/prep-diag2.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/prep-diag2.td`
Purpose: checks malformed `#else` lines with extra non-comment tokens. The test intentionally places a bad `#else/* ... */class C;` inside a branch so the parser must diagnose it regardless of macro state. Risks/study notes: ensures directive syntax validation is not skipped just because the region may be inactive.
