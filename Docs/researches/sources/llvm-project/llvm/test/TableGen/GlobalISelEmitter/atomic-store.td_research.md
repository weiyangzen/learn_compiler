# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/atomic-store.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/atomic-store.td`
Purpose: imports an `atomic_store_8` pattern and verifies the generated matcher uses opcode, atomic-ordering, memory-size, value-type, and pointer checks in the right positions. Integration role is store-pattern lowering for atomics; risk is operand-order inversion or treating the pointer operand as a typed scalar instead of pointer-to-any.
