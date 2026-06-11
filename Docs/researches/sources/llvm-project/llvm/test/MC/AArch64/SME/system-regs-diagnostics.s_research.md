# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs-diagnostics.s

Source group: `group-006714-ccffffa77c82`
Grouped report: `Docs/researches/groups/group-006714-ccffffa77c82_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/system-regs-diagnostics.s`
Negative test for SME system register accesses and SVCR pseudo-immediates. It ensures read-only registers (`ID_AA64SMFR0_EL1`, `SMIDR_EL1`) are rejected by `msr`, and that `msr SVCRSM/SVCRZA/SVCRSMZA, #imm` accepts only `0` or `1`. Integration role is system-register operand validation rather than encoding coverage.
