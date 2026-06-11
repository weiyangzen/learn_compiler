# Research: sources/llvm-project/llvm/test/MC/WebAssembly/call-indirect-relocs.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/call-indirect-relocs.s`
Purpose: verifies that `call_indirect` with an explicit table under `+reference-types` emits both type-index and table-number relocations. Important symbols are `test0` and `empty_fref_table`; `obj2yaml` checks the TYPE, TABLE, CODE relocation entries, and linking symbol table. Risk: relocation offsets and raw body bytes are exact and can shift with assembler encoding changes. Study note: compare the textual `call_indirect empty_fref_table, (i32, f64) -> ()` with `R_WASM_TYPE_INDEX_LEB` plus `R_WASM_TABLE_NUMBER_LEB`.
