# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tables.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tables.s`
Purpose: object/printer/encoding coverage for table declarations and table instructions under `+reference-types`. Important symbols are tables `foo`, `bar`, `table1`, `table2` and functions `copy_tables`, `table_get`, `table_set`, `table_grow`, `table_fill`; checks cover `.tabletype` minima/maxima, encodings for `table.size/copy/get/set/grow/fill`, `R_WASM_TABLE_NUMBER_LEB` relocations, and linking symbol table entries for tables. Risk: relocation offsets and table indices are pinned. Study note: this is the best local reference for table instruction syntax and table section metadata.
