# Research: sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/wasm-32bit-tombstone.s

Source group: `group-006996-22991af24aea`
Grouped report: `Docs/researches/groups/group-006996-22991af24aea_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-debuginfo-analyzer/WebAssembly/wasm-32bit-tombstone.s`
- Purpose/role: Tests wasm32 DWARF tombstone detection for dead-code `DW_AT_low_pc = 0xffffffff`.
- Key content: Single function `foo`; the subprogram DIE’s `DW_AT_low_pc` is manually tombstoned. RUN lines validate both `llvm-debuginfo-analyzer` discarded-element view and `llvm-dwarfdump` text `(dead code)`.
- Risks/study notes: Important ABI/debug edge case for 32-bit address tombstones; comments document exact manual mutation from compiler output.
