# Research: sources/llvm-project/llvm/test/MC/WebAssembly/globaltype-invalid.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/globaltype-invalid.s`
Purpose: negative coverage for `.globaltype` grammar and modifier validation. It checks missing symbol/type/modifier tokens, bad commas, unknown type `i42`, and unknown modifier `unmutable`. Risk: exact diagnostic text/columns are part of the test contract. Study note: only `immutable` is recognized as a modifier here.
