# Research: sources/llvm-project/llvm/test/MC/WebAssembly/func-end-errors.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/func-end-errors.s`
Purpose: ensures Wasm functions must be explicitly terminated with `end_function` and that unmatched synthetic function blocks diagnose at EOF/function boundary. Important symbols are `test0/1/2`; the test uses absence/misplacement of `end_function` to force `Unmatched block construct(s) at function end: function`. Risk: line numbers are deliberate and brittle. Study note: unlike many other assembly syntaxes, Wasm MC uses `end_function` as a structural delimiter, not just an instruction alias.
