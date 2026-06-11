# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/addha-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addha-diagnostics.s`
Negative SME test for `addha`, covering invalid ZA tile names, illegal matrix forms like `za0h`/`za0v`, and restricted predicates `p0..p7/m`. The dual feature setup `+sme,+sme-i16i64` reflects that `.s` and `.d` forms have different feature requirements and tile ranges. Integration role is operand-class validation for horizontal accumulate instructions; risk is matrix operand parser regressions.
