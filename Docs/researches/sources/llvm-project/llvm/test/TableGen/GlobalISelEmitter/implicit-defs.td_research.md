# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/implicit-defs.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/implicit-defs.td`
Purpose: skipped-pattern diagnostics for patterns that define physical registers or whose source-pattern defs have no use while the destination MI has none. Integration role is importer safety around implicit defs/uses and side effects; risk is accepting semantically unsound patterns.
