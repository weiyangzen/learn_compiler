# Research: sources/llvm-project/llvm/test/MC/WebAssembly/reloc-directive.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/reloc-directive.s`
Purpose: tests the explicit `.reloc` directive in both printed assembly and emitted reloc tables. Important symbols are function `get_addr_func` and data `function_index_data`; one relocation targets code (`R_WASM_MEMORY_ADDR_SLEB` at `get_addr_func+2`) and another targets data (`R_WASM_FUNCTION_INDEX_I32`). Risk: depends on hand-crafted instruction padding to land the relocation in a canonical 5-byte SLEB field. Study note: the four `nop`s are structural test scaffolding, not semantics.
