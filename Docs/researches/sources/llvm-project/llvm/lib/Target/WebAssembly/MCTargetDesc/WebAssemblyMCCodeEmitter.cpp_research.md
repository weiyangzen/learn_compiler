# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCCodeEmitter.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCCodeEmitter.cpp`
- Purpose: encodes Wasm `MCInst`s into binary bytes and fixups.
- Important logic: emits opcode bytes from TableGen-generated `getBinaryCodeForInstr`, handles prefixed opcodes, special br_table count emission, combined memarg+memorder encoding, valtype-vector emission for typed select, and symbolic operands via padded LEB fixups with Wasm-specific fixup kinds.
- Integration/risk/study notes: depends on `MCFixup`, `MCInstrInfo`, LEB128 helpers, and generated `WebAssemblyGenMCCodeEmitter.inc`; `getEncodedMemOrder` uses opcode-name string matching for RMW/CMPXCHG cases, which is brittle; malformed operand shapes lead to asserts or fatal errors.
