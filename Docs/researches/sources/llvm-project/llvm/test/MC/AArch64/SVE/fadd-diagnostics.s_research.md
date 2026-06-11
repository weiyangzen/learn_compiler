# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fadd-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fadd-diagnostics.s`
Broad negative test for `fadd`, covering legal immediate FP literals (`0.5` or `1.0` only), tied operands in predicated forms, element-width restrictions, restricted predicate range, and movprfx constraints for both predicated and unpredicated binary forms. It is a good study file for the many syntax variants of one SVE FP opcode family.
