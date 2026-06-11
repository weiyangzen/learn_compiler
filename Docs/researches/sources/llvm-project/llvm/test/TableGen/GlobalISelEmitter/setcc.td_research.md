# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/setcc.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/setcc.td`
Purpose: tests GlobalISel lowering for `setcc` over floating and integer compares, plus rejection of malformed condition-code operands. Important symbols are `FCMPOEQ`, `ICMPEQ`, `FCMP_NOTCC`; dependencies are GlobalISel common scaffolding and warning capture. Integration role: verifies compare predicate extraction into `GIM_CheckCmpPredicate` for `G_FCMP`/`G_ICMP` and confirms non-`CondCode` operands are skipped. Risk/study note: useful to see the emitter’s narrow supported form for `setcc`.
