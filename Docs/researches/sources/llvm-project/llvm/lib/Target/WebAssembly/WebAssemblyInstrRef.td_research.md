# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrRef.td

Source group: `group-006606-c2fa6aad13ee`
Grouped report: `Docs/researches/groups/group-006606-c2fa6aad13ee_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrRef.td`
Adds reference-type instructions: `ref.null`, reference `select`, `ref.is_null`, `ref.test`, `ref.cast`, `ref.func`, and typed `select`. Key configuration is feature gating: most of this requires `HasReferenceTypes`, while typed function-reference cast/test needs `HasGC`; `SELECT_T` is defined as an MC-layer instruction with a custom `typelist` asm operand. Integration role is to bridge LLVM IR intrinsics/selects onto wasm reference semantics while keeping the standard numeric `select` instructions for ISel. Risks/study notes: typed select here is explicitly assembler/disassembler support rather than a normal register-level ISel opcode, so codegen and MC semantics are intentionally split.
