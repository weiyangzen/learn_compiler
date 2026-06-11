# Research: sources/llvm-project/llvm/test/DebugInfo/llvm-symbolizer-bbsections-test.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/llvm-symbolizer-bbsections-test.s`
Purpose: stress test for symbolization across reordered basic-block sections. Important symbols are `main.__part.N` fragments, `_Z1fi/_Z1gi/_Z1hi`, and the range lists in `.debug_ranges` that stitch the discontiguous `main` back together; integration is `llvm-symbolizer` on addresses landing in different fragments. Risk: hand-reordered text plus manual ranges makes this sensitive to address math, but that is exactly what it is guarding.
