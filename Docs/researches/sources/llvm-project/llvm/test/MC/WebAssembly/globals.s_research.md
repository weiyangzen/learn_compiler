# Research: sources/llvm-project/llvm/test/MC/WebAssembly/globals.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/globals.s`
Purpose: creates and accesses real Wasm globals with multiple scalar types. Important symbols are `foo_global`, `global2`, `global3`, `global4`, and functions `read_global`/`write_global`; YAML checks pin mutability/default init expressions and linking symbol-table entries for each global. Risk: the source intentionally writes `global2` even though it is declared `immutable`, so the file is testing assembly/object formation rather than semantic rejection here. Study note: default zero initializers vary by type and mutability is carried in the GLOBAL section, not the symbol table.
