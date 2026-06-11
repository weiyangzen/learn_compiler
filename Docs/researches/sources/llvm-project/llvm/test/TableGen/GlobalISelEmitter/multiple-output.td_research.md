# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/multiple-output.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/multiple-output.td`
Purpose: exercises GlobalISel pattern emission for multi-result patterns. Key symbols are `LDPost`/`G_POST_LOAD`, `TWO_INS`/`G_TWO_IN`, `ImplicitDefInstr`, `TwoOutsInstr`, plus `GINodeEquiv` and `Pat`; dependencies are `Target.td` and `GlobalISelEmitterCommon.td`. Integration role: verifies when the emitter can `GIR_MutateOpcode` in place versus when it must `GIR_BuildRootMI`/`GIR_BuildMI`, and how temp regs, dead defs, implicit defs, and nested multi-out instructions are serialized into match-table opcodes. Risk/study note: this test is highly coupled to exact generated opcode order and operand indexing, so even harmless emitter refactors can break checks.
