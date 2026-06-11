# Research: sources/llvm-project/llvm/test/MC/WebAssembly/common-error.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/common-error.s`
Purpose: negative test proving `.comm` is rejected for Wasm. It depends on `not llvm-mc` and exact diagnostic text for `x` and `y`; integration role is guarding unsupported common-symbol handling in the assembler. Risk: line numbers and wording are fragile by design. Study note: this documents a backend limitation, not a parse ambiguity.
