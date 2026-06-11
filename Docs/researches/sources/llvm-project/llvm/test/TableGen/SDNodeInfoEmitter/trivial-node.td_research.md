# Research: sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/trivial-node.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SDNodeInfoEmitter/trivial-node.td`
Minimal positive SDNodeInfoEmitter test. `my_noop` under `MyTarget` checks that `-gen-sd-node-info` emits the target namespace enum, opcode-end constant, name storage, dummy VT/constraint tables, and one `SDNodeDesc`; dependency is `llvm/Target/Target.td`. It serves as a baseline for generated SD node metadata layout.
