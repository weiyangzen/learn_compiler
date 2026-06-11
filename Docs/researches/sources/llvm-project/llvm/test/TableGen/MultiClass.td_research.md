# Research: sources/llvm-project/llvm/test/TableGen/MultiClass.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MultiClass.td`
Purpose: baseline multiclass expansion test with scoped `let`. Important symbols are `C1`, multiclass `t`, `defm FOO`, `defm BAZ`; dependency is plain TableGen output. Integration role: checks field overrides inside multiclass defs and propagation of outer `let zing = 4`. Risk/study note: basic but foundational for later inheritance cases.
