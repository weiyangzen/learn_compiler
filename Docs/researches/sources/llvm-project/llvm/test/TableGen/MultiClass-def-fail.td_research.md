# Research: sources/llvm-project/llvm/test/TableGen/MultiClass-def-fail.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MultiClass-def-fail.td`
Purpose: negative test for using `def` instead of `defm` with a multiclass. Important symbols are multiclass `M2` and `def rec1 : M2`; dependency is core parser/semantic checking. Integration role: expects a targeted error suggesting `defm`. Risk/study note: good usability diagnostic test.
