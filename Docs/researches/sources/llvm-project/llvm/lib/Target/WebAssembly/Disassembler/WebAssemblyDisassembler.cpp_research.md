# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/Disassembler/WebAssemblyDisassembler.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Disassembler/WebAssemblyDisassembler.cpp`
- Purpose: MC-layer Wasm disassembler that turns raw bytes into `MCInst`s and registers itself for both `wasm32` and `wasm64`.
- Important logic: `nextByte`/`nextLEB`/`parseImmediate` helpers decode byte, LEB128, and fixed-width immediates; `getInstruction` uses `WebAssemblyGenDisassemblerTables.inc`, handles prefix opcodes, memarg+memorder packing, block signatures, `br_table`, `try_table` catch lists, and typed `select` valtype vectors.
- Integration/risk/study notes: depends on `BinaryFormat/Wasm`, `MCDisassembler`, `MCSymbolWasm`, and MC type utilities; `onSymbolStart` prints section/function metadata and `.local` directives directly to `outs()`, which is a notable side effect; unknown/unsupported operand kinds and malformed encodings fail or `llvm_unreachable`.
