# Research: sources/llvm-project/llvm/test/TableGen/LetInsideMultiClasses.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/LetInsideMultiClasses.td`
Purpose: tests `let` scoping inside nested multiclass instantiation. Important symbols are `Instruction`, `basic_r`, `basic_ss`, and `defm ADD`; dependency is plain TableGen plus output checks. Integration role: ensures `let IsDouble = 1` around an inner `defm` affects all records instantiated inside that scope, while other scoped `name` overrides remain local. Risk/study note: older leak-related `XFAIL` suggests historical memory-tool instability, not semantic uncertainty.
