# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclb-diagnostics.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sbclb-diagnostics.s`
Purpose: negative tests for `sbclb`, rejecting unsupported narrow widths and forbidding use after predicated `movprfx`. Integration role is validator coverage for subtract-with-carry long/bottom forms. Study note: only `.s` and `.d` are legal, which the diagnostics imply by rejecting `.b/.h`.
