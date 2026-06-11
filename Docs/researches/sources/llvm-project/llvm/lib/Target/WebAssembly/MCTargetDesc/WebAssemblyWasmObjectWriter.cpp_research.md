# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyWasmObjectWriter.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyWasmObjectWriter.cpp`
- Purpose: maps MC fixups and symbol specifiers to concrete Wasm relocation types.
- Important logic: `getRelocType` first handles expression specifiers like `S_GOT`, `S_TBREL`, `S_TLSREL`, `S_MBREL`, `S_TYPEINDEX`, `S_FUNCINDEX`, then falls back to fixup kind plus symbol/section classification for `fixup_*` and `FK_Data_4/8`.
- Integration/risk/study notes: depends on correct `MCSymbolWasm` typing from earlier passes; several 64-bit/global/section-offset cases are explicitly unimplemented or unreachable, so feature growth must touch this file.
