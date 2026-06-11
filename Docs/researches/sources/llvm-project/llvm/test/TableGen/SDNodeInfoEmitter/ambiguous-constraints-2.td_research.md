# Research: sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/ambiguous-constraints-2.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/ambiguous-constraints-2.td`
Purpose: tests duplicate opcode names where some constraints agree and others conflict. Important symbols are `my_node_1a/b` and `my_node_2a/b`; dependency is sd-node-info emitter. Integration role: verifies identical constraints are retained (`NODE_1`), while mixed typed/untyped variants drop the ambiguous constraint (`NODE_2`). Risk/study note: this clarifies the emitter’s merge rule: keep intersection, discard conflicts.
