# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti2-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/luti2-diagnostics.s`
Negative tests for SME2p1 `luti2`, focused on lane bounds and vector-list shape. The visible legal families imply 2-vector and 4-vector destination lists over `.h` and `.b`, with lane ranges `[0,7]` for 2-vector forms and `[0,3]` for 4-vector forms; invalid `.d` suffix use is also rejected. Study note: the duplicated lane-range cases reflect separate `.h` and `.b` parser paths.
