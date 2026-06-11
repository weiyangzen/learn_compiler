# Research: sources/llvm-project/llvm/test/DebugInfo/invalid-inlined-subroutine.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/invalid-inlined-subroutine.s`
Purpose: malformed-DWARF robustness test for `llvm-symbolizer`. It intentionally encodes a top-level DIE as `DW_TAG_inlined_subroutine` instead of `DW_TAG_subprogram`, while keeping line info for `main`; integration checks that symbolization still resolves to `main` and the correct source location. Study note: good example of tests that validate tolerant consumers rather than valid producers.
