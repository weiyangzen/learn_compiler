# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/fdiv.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/fdiv.s`
Purpose: checks FP divide family `vfdiv` and reverse-divide `vfrdiv` in vector/vector and vector/scalar-FP forms. Dependencies are `+zve32f` and objdump round-trip checks. Integration role: ensures the assembler distinguishes direct and reversed scalar operand semantics while preserving correct opcode encodings. Study note: `vfrdiv.vf` is a good example of an operation that looks like a simple alias but is encoded separately.
