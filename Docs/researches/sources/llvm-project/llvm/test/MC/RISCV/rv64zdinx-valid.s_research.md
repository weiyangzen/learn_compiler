# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zdinx-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zdinx-valid.s`
Positive RV64 `Zdinx` conversion test for `fcvt.l.d`, `fcvt.lu.d`, `fcvt.d.l`, and `fcvt.d.lu`, all using GPRs as FP operands, with rounding modes and RV32 rejection checks. Integration-wise this is a focused register-class and XLEN gate for D-in-integer-register encoding support.
