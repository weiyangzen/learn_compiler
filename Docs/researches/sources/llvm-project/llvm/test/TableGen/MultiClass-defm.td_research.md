# Research: sources/llvm-project/llvm/test/TableGen/MultiClass-defm.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/MultiClass-defm.td`
Purpose: positive coverage for `defm`, nested multiclasses, `NAME`, and deferred `!cast`. Important symbols are `A`, `B`, `M0`, `M1`, `M2`, and `defm d0/d1`; dependency is multiclass expansion semantics. Integration role: verifies generated names, cast-to-locally-instantiated defs, and use of `NAME` in both record bodies and nested `defm` arguments. Risk/study note: pairs naturally with the failing variant above.
