# Research: sources/llvm-project/llvm/test/MC/X86/apx/pseudo-rex2.s

Source group: `group-006963-c4429b6936b4`
Grouped report: `Docs/researches/groups/group-006963-c4429b6936b4_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/pseudo-rex2.s`
Verifies that the pseudo-prefix `{rex2}` requests actual REX2 emission on otherwise standard instructions, including a mandatory-prefix case for `popcnt`. Study note: the printed assembly drops the pseudo and shows normal mnemonics, so this file is specifically about prefix-selection behavior.
