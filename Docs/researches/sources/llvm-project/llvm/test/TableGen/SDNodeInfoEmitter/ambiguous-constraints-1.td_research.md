# Research: sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/ambiguous-constraints-1.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/ambiguous-constraints-1.td`
Purpose: tests duplicate opcode names with incompatible constraints. Important symbols are `my_node_a` and `my_node_b`, both naming `MyTargetISD::NODE` but with `i32` vs `f32`; dependency is sd-node-info emitter. Integration role: verifies ambiguity collapses to one opcode with no retained constraints rather than generating contradictory metadata. Risk/study note: emitter chooses conservative erasure when definitions disagree.
