# Research: sources/llvm-project/llvm/test/MC/WebAssembly/section-symbol.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/section-symbol.s`
Purpose: regression test for referring to a section symbol from another section. Important sections are `.debug_abbrev` and `.debug_info`; `.int32 .debug_abbrev0` checks the current Wasm section-symbol naming convention that appends `0`. Risk: comment notes this is a known imperfect behavior and the suffix is effectively contractual for now. Study note: the test documents current section-symbol spelling rather than ideal syntax.
