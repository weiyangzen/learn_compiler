# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-fp-armv8.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-fp-armv8.s`
Purpose: negative coverage for ARMv8 FP instructions under missing `neon` or wrong operand/register classes. Important symbols include invalid `vsel*`, `vmaxnm*`, `vcvt*`, `vrint*`, and predicated forms that should be rejected; configuration is `-triple armv8 -mattr=-neon`. Integration role is feature gating and operand validation for ARMv8 FP extensions; risk is many overlapping failure modes, so wording changes can be fragile.
