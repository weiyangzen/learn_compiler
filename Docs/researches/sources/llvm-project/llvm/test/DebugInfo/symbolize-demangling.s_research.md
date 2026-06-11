# Research: sources/llvm-project/llvm/test/DebugInfo/symbolize-demangling.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/symbolize-demangling.s`
Purpose: basic ELF-side demangling test for C++, plain C, and Rust. Important symbols are `_Z1fv`, `g`, `baz`, and `_RNvC1x1y`; dependency is mostly the assembler’s generated line info via `-g`. Study note: this is the small baseline that complements the more decorated MinGW variant.
