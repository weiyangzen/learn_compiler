# Research: sources/llvm-project/llvm/test/tools/llvm-ml/macro_function.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/macro_function.asm`
Purpose: tests function-like macros with `EXITM`, nested invocation, recursion, text-vs-expression recursion, and expansion into directive names. Important symbols/configuration: `identity`, `offsetof`, recursive `factorial/factorial2`, numeric `fibonacci`, `@CatStr`, and custom concatenation macro used to synthesize `PROC`. Dependencies/integration: combines macro expansion with expression folding and parser re-entry after expansion. Risks/study notes: recursive macros are a strong stress test for expansion order and termination.
