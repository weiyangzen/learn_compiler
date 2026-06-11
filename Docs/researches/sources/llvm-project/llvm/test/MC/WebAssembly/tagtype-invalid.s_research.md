# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tagtype-invalid.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tagtype-invalid.s`
Purpose: negative parsing coverage for `.tagtype`. It verifies rejection of non-identifier symbol names, trailing `, i32`, and extra tokens like `pub`. Risk: because `.tagtype` grammar is small, the diagnostics are extremely specific. Study note: the accepted form here is bare `.tagtype <sym> <valtypes...>` without comma separators.
