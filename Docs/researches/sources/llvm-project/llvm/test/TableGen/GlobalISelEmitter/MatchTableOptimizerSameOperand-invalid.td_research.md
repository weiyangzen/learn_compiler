# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerSameOperand-invalid.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/MatchTableOptimizerSameOperand-invalid.td`
Purpose: ensures same-operand checks stay on the right specialized branches when generic `select` and nested `setcc+sub` forms coexist. The critical checks are `GIM_CheckIsSameOperand` against the folded `G_SUB` operand and distinct `ICMP_EQ`/`ICMP_NE` branches; risk is hoisting equality constraints into a shared header where they do not apply.
