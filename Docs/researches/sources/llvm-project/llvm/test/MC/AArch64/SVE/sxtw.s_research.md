# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtw.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtw.s`
Positive regression for `sxtw z*.d, p*/m, z*.d`, including legal `movprfx` pairings and exact encodings. It integrates as the minimal sign-extension-width case and is easy to maintain because the legal space is so small.
