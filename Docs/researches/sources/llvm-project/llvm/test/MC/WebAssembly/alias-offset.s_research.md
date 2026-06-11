# Research: sources/llvm-project/llvm/test/MC/WebAssembly/alias-offset.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/alias-offset.s`
Tests WebAssembly symbol aliases created via `.set sym_b, sym_a + 4`, verifying symbol table size/address propagation and that code relocations still reference `sym_a`/`sym_b` correctly. Dependencies are wasm object writer symbol-table layout, relocation emission (`R_WASM_MEMORY_ADDR_*`), and disassembly. Role is ABI-relevant because alias-with-offset must preserve object semantics. Study note: `sym_b` becomes a data object starting mid-object, with size adjusted to the suffix.
