# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerSameOperand.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerSameOperand.td`
Purpose: smaller same-operand hoisting regression showing a common header may be shared, but operand-equality checks must remain branch-local because each branch compares against a different recorded operand. Study the absence of `GIM_CheckIsSameOperand` in the shared prefix; risk is optimizer over-hoisting structural constraints.
