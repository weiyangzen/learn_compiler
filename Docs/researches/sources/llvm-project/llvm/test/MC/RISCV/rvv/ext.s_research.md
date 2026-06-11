# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/ext.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/ext.s`
Purpose: verifies sign/zero extension instructions `vzext.*` and `vsext.*` for extension factors `vf2`, `vf4`, and `vf8`. Dependencies are minimal RVV enablement and standard negative gating checks. Integration role: covers a compact but important opcode family that widens element widths without involving scalar operands or immediates. Risk/study note: these mnemonics are easy to confuse with the widening arithmetic/conversion families; this file isolates the pure extend instructions.
