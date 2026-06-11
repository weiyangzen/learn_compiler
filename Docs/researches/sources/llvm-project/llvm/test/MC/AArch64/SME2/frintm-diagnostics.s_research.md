# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/frintm-diagnostics.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/frintm-diagnostics.s`
This is the negative parser suite for `frintm`, structurally matching `frinta-diagnostics.s`. It verifies rejection of malformed list lengths, misaligned starting registers, and suffix mismatches between source and destination list operands. The risk is mostly duplication drift: these files intentionally pin identical parser rules across separate opcodes.
