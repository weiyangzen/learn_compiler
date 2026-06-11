# Research: sources/llvm-project/llvm/test/TableGen/MultiClass-defm-fail.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MultiClass-defm-fail.td`
Purpose: negative test for unresolved `!cast` during top-level `defm` expansion. Important symbols are classes `A`, `B`, multiclasses `M0`, `M1`, and top-level `defm d1`; dependency is multiclass instantiation and deferred cast resolution. Integration role: checks error reporting carries both the undefined record reference and multiclass instantiation notes. Risk/study note: illustrates that some casts are only forced at top-level expansion time.
