# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-intrinsics.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/match-table-intrinsics.td`
Purpose: end-to-end combiner emission for intrinsic patterns. `IntrinTest0` rewrites one intrinsic into two, while `SpecialIntrins` checks opcode selection for convergent and side-effecting intrinsic forms plus memoperand merging. Role: ensures combiner emission understands intrinsic IDs and picks correct GenericISel opcodes (`G_INTRINSIC`, `G_INTRINSIC_W_SIDE_EFFECTS`, convergent variants). Study note: this is ABI-relevant for preserving side-effect/convergence semantics.
