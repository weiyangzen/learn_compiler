# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmle-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmle-diagnostics.s`
Negative test for `fcmle`, mirroring `fcmge-diagnostics.s` but for the alias-facing mnemonic. It rejects invalid predicate widths, nonzero literals, and illegal movprfx-following sequences.
