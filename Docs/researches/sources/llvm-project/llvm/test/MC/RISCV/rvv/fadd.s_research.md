# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fadd.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fadd.s`
Purpose: positive/negative coverage for floating add and widening add instructions under `+zve32f`, including `vfadd`, `vfwadd`, and widening-accumulate forms `vfwadd.w*`. Important configuration is that the test uses `+zve32f` instead of full `+v`, showing the assembler accepts this subset for FP vector ops. Integration role: verifies FP/vector operand class handling (`vf` scalar FP regs vs `vv`) and widening opcode selection. Study note: compare `.vv/.vf` and `.wv/.wf` encodings to see how widening-source form is encoded separately from plain widening add.
