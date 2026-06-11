# Research: sources/llvm-project/llvm/test/MC/RISCV/zicfilp-valid.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/zicfilp-valid.s`
Purpose: positive test for `lpad` assembly/disassembly both with and without `+experimental-zicfilp`. Important symbol/config detail: `lpad 22` prints as `auipc zero, 22` in the asm stream while disassembly still shows `lpad 22`; integration role is canonicalization coverage for a permanently-available instruction spelling; risk is alias-printing drift between assembler and disassembler.
