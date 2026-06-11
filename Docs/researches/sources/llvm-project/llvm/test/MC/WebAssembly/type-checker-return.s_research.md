# Research: sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-return.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/type-checker-return.s`
Purpose: positive assembly of return-related cases showing unreachable code is stack-polymorphic. Important symbols are three functions using `return`, `return_call_indirect`, and `return_call`, plus `fn_void_to_void`; despite extra pushed values, the file expects no diagnostics from `llvm-mc`. Risk: success-only test means it mainly guards against over-eager checker failures. Study note: this pairs with the negative return tests in `type-checker-errors.s` to show accepted unreachable-state behavior.
