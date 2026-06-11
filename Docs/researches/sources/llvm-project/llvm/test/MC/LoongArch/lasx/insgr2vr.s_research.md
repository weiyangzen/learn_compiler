# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/insgr2vr.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/insgr2vr.s`
Purpose: checks insertion of GPR elements into LASX vectors via `xvinsgr2vr.{w,d}`. Important detail: objdump prints the canonical named GPR aliases (`$s7`, etc.) even though the source uses numeric `rN`. Role: protects cross-register-class operand handling. Study note: element-index immediate legality is covered in `invalid-imm.s`.
