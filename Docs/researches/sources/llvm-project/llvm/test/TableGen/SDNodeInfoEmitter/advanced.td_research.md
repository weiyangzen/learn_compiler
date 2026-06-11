# Research: sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/advanced.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/advanced.td`
Purpose: full-feature test for SD node info emission. Important symbols are `my_node_1/2/3`, complex `SDTypeProfile` constraints, node properties like `SDNPHasChain`, `SDNPMayStore`, `SDNPVariadic`, `IsStrictFP`, and `TSFlags`; dependency is `-gen-sd-node-info`. Integration role: verifies enum generation, name table, type-constraint table canonicalization, and `SDNodeDesc` metadata packing including flags and strict-FP markers. Risk/study note: best single reference for emitted SDNodeInfo structure layout.
