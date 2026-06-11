# Research: sources/llvm-project/llvm/test/MC/WebAssembly/tabletype-invalid.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/tabletype-invalid.s`
Purpose: parser-diagnostic coverage for malformed `.tabletype` directives. It checks missing identifiers, bad type token `i42`, missing integer minima/maxima, and trailing commas. Risk: exact diagnostic locations are part of the test. Study note: the grammar here expects `<sym>, <reftype>[, min[, max]]`.
