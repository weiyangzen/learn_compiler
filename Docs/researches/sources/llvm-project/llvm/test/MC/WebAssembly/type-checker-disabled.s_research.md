# Research: sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-disabled.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-disabled.s`
Purpose: confirms `-no-type-check` suppresses typing errors. Important symbols are `correctly_typed` and deliberately `incorrectly_typed`; both should assemble despite the second returning `i32` without pushing one. Risk: only assembler acceptance is covered. Study note: this separates parser/encoder behavior from the optional static type-check pass.
