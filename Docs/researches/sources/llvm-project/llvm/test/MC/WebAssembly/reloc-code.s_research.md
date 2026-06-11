# Research: sources/llvm-project/llvm/test/MC/WebAssembly/reloc-code.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-code.s`
Purpose: verifies code-section relocations for direct calls, indirect calls, and relocatable memory operands, with and without `+reference-types`. Important symbols are globals/data `a`, `b`, undefined functions `c`, `d`, and `f1`; `llvm-readobj -r --expand-relocs` checks `R_WASM_MEMORY_ADDR_LEB`, `R_WASM_TYPE_INDEX_LEB`, `R_WASM_FUNCTION_INDEX_LEB`, and, under reference-types, added `R_WASM_TABLE_NUMBER_LEB` relocations for `__indirect_function_table`. Risk: relocation offsets depend on exact instruction encoding lengths. Study note: this clearly shows the MVP vs reference-types difference in `call_indirect` lowering.
