# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_missing.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.3a-complex_missing.s`
- Purpose: verifies all complex-number mnemonics fail cleanly when `complxnum/fcma` is absent, even if `fullfp16` is present.
- Important symbols/configuration: runs with `+v8.3a,-complxnum,+fullfp16` and with only `+fullfp16`; every instruction must report `instruction requires: fcma`.
- Dependencies: feature decomposition between complex-number support and FP16 support.
- Integration role: prevents accidental enabling of `fcmla/fcadd` through FP16 alone or through base v8.3a.
- Risks: very repetitive; easy to miss if only a subset starts incorrectly assembling.
- Study notes: this file is purely about feature gating, not encoding or operand legality.
