# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-neon-v8.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-neon-v8.s`
Purpose: negative tests for ARMv8 NEON/crypto-style instructions under missing FPARMv8 or invalid operand classes, including non-predicable forms. Important symbols cover `vmaxnm`, `vcvt*`, `vrint*`, AES/SHA ops, `vmull.p64`, and VFP-vs-NEON predication mismatches. Integration role is NEON parser, feature gating, and operand diagnostics; study note: several errors intentionally distinguish “invalid instruction” from “operand must be ...” to verify matcher specificity.
