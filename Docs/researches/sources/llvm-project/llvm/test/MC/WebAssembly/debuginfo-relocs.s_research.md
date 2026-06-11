# Research: sources/llvm-project/llvm/test/MC/WebAssembly/debuginfo-relocs.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/debuginfo-relocs.s`
Purpose: verifies metadata-section relocations pick Wasm-specific relocation types based on symbol kind. Important symbols are defined `bar`, undefined `undef`, and local data `.Ld`; `.debug_info` checks emit `R_WASM_FUNCTION_OFFSET_I32` for functions and `R_WASM_SECTION_OFFSET_I32` for data/section references. Risk: section/symbol indices must stay stable. Study note: this captures the distinction between debug custom sections and regular data/code relocation rules.
