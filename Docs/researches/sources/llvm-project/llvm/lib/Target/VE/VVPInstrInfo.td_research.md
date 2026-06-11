# Research: sources/llvm-project/llvm/lib/Target/VE/VVPInstrInfo.td

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VVPInstrInfo.td`
- Purpose: defines the VVP SDNode layer used between generic LLVM vector DAG nodes and concrete VE instructions.
- Important symbols/configuration: SDTypeProfiles cover load/store/gather/scatter, unary/binary/ternary FP/int ops, select, setcc, and reductions; helper patfrags `vvp_commutative` and `vvp_fma_commutative` normalize operand order; declared nodes include `vvp_add`, `vvp_load`, `vvp_ffma`, `vvp_reduce_*`, `vvp_select`, `vvp_setcc`.
- Dependencies/integration: consumed by pattern files like `VVPInstrPatternsVec.td` and by C++ lowering/legalization that emits `VEISD::VVP_*` nodes.
- Risks/study notes: this layer is not the final machine instruction set; it is a target-specific legalized vector IR, so understanding it is key before studying pattern selection.
