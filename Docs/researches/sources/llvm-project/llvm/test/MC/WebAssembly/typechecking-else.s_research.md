# Research: sources/llvm-project/llvm/test/MC/WebAssembly/typechecking-else.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/typechecking-else.s`
Purpose: success test for reference-typed `if/else` under object emission. Important symbols are table `objects` and function `handle_value`; the control flow selects between `ref.null_extern` and `table.get objects` while returning `externref`. Risk: no FileCheck means only assembly success is asserted. Study note: it specifically protects type propagation across the `else` arm for reference values.
