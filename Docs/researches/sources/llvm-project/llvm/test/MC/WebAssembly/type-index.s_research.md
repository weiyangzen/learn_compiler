# Research: sources/llvm-project/llvm/test/MC/WebAssembly/type-index.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-index.s`
Purpose: minimal test that `call_indirect` synthesizes the right extra function type and imports the default indirect-function table. Important symbol is `test0`; YAML checks the two TYPE entries, imported `__indirect_function_table`, code relocations for `R_WASM_TYPE_INDEX_LEB` and `R_WASM_TABLE_NUMBER_LEB`, and table symbol in linking metadata. Risk: depends on default table import conventions. Study note: this is the smallest object-level example of type-index creation caused by an indirect call signature distinct from the enclosing function.
