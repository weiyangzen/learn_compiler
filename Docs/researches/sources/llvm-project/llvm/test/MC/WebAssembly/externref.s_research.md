# Research: sources/llvm-project/llvm/test/MC/WebAssembly/externref.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/externref.s`
Purpose: object-level test for `externref` globals and function signatures. Important symbols are mutable global `my_global` plus `read_externref`, `write_externref`, and `call_with_ref`; the YAML check verifies a GLOBAL section entry with `EXTERNREF`, `Mutable: true`, and `REF_NULL EXTERNREF` initialization. Risk: narrow coverage, but it pins default init semantics for ref globals. Study note: storing a reference global only needs `.globaltype ... externref`; no explicit initializer appears in source.
