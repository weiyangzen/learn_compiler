# Research: sources/llvm-project/llvm/test/MC/WebAssembly/functype-invalid.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/functype-invalid.s`
Purpose: parser-diagnostic coverage for malformed `.functype` directives. It exercises missing names/parens/arrows, unknown value type `i42`, malformed parameter lists, and trailing garbage after a complete signature. Risk: line/column positions are exact and sensitive. Study note: this is the compact grammar reference for `.functype` parsing failures.
