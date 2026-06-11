# Research: sources/llvm-project/llvm/test/TableGen/name-resolution-consistency.td

Source group: `group-006993-337f4b75fc5c`
Grouped report: `Docs/researches/groups/group-006993-337f4b75fc5c_research.md`

## `sources/llvm-project/llvm/test/TableGen/name-resolution-consistency.td`
Purpose: validates `NAME` resolution across nested `multiclass`, `defm`, and inheritance contexts. Important symbols are multiclasses `A`, `B`, `D`, class `C`, and generated names like `B0ba` and `xB0cz`; integration is the basic record builder and name resolver. Risks/study notes: the test is about consistency, not just final names, and protects against subtle scope regressions where `NAME` could resolve to the wrong expansion frame.
