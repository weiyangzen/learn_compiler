# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-mte-error.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-mte-error.s`
Very broad negative test for Memory Tagging Extension syntax and operand rules. It covers malformed forms of `irg`, `addg/subg`, `gmi`, tagged stores/loads (`stg/stzg/st2g/stz2g/stgp/ldg/ldgm/stgm/stzgm`), MTE sysregs, and `subp/subps/cmpp`, asserting register-class limits, immediate ranges/alignment, SP/XZR restrictions, and operand counts. Integration role is parser/diagnostic hardening; risk is high because the test is large and tightly coupled to exact messages.
