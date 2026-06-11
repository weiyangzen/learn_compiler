# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch_extension-negative.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/directive-arch_extension-negative.s`
Negative test for `.arch_extension sve2+nosve`, confirming `nosve` suppresses both SVE and SVE2 availability for later instructions. The file protects extension-merging semantics, which are easy to regress when feature implication tables change.
