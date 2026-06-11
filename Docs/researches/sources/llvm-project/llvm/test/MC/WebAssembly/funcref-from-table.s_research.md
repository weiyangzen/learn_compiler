# Research: sources/llvm-project/llvm/test/MC/WebAssembly/funcref-from-table.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/funcref-from-table.s`
Purpose: verifies a function can return `funcref` obtained from a table. Key symbols are global table `__indirect_function_table` and function `obtain_funcref_from_table_index`; `obj2yaml` checks the type signature `I32 -> FUNCREF`. Risk: minimal coverage, no explicit relocation check. Study note: this is the direct table-typed counterpart to `externref` examples elsewhere.
