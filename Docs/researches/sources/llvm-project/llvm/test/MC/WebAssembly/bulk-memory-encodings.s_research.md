# Research: sources/llvm-project/llvm/test/MC/WebAssembly/bulk-memory-encodings.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/bulk-memory-encodings.s`
Purpose: encoding test for bulk-memory opcodes on both `wasm32` and `wasm64`. Key configuration is `split-file` into `wasm32.s`/`wasm64.s` plus `-mattr=+bulk-memory`; it verifies `memory.init`, `data.drop`, `memory.copy`, and `memory.fill` byte encodings while varying address operand widths between 32-bit and 64-bit. Risk: only encodings are checked, not object-level relocations or semantic typing. Study note: the immediate pairs show memory/data segment indices explicitly.
