# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips5.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips5.s`
- Purpose/coverage: negative test for MIPS V/r5-era instructions that r6 should reject with feature errors, including paired-single arithmetic/conversions (`add.ps`, `sub.ps`, `mul.ps`, `cvt.ps.pw`, `cvt.pw.ps`, `pll/plu/pul/puu.ps`) and indexed FP loads/stores (`luxc1`, `suxc1`).
- Notes: Like other `invalid-mips*.s` files, it uses line-based stderr checking and acts as feature-removal coverage. The coexistence of this file and the paired-single wrong-error file highlights mixed diagnostic paths for the same general ISA family.
