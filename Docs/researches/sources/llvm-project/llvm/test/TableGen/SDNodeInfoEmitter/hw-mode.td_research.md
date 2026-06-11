# Research: sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/hw-mode.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/hw-mode.td`
Purpose: tests `ValueTypeByHwMode` inside SD node type constraints. Important symbols are modes `M1/2/3`, `VT1/2/3`, and `my_node_1/2/3`; dependency is sd-node-info emitter. Integration role: verifies hw-mode VT tables are materialized separately and referenced from `SDTCisVT`/`SDTCVecEltisVT` constraints with table indices instead of direct `MVT` constants. Risk/study note: useful when SD node legality or typing varies by hw mode.
