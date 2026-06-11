# Research: sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/namespace.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/namespace.td`
Purpose: tests `-sdnode-namespace` filtering and namespace selection. Important symbols are `node_1` in `MyTargetISD`, `node_2` in `MyCustomISD`, and command-line override cases `EmptyISD` / `MyCustomISD`; dependency is sd-node-info emitter flag handling. Integration role: verifies only nodes in the chosen namespace are emitted and that empty selections still produce valid empty tables. Risk/study note: namespace selection is a generation-time filter, not just cosmetic renaming.
