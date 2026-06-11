# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/and.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/and.s`
Purpose: basic MC coverage for integer vector `vand` in `vv`, `vx`, and `vi` forms, masked and unmasked. Dependencies are standard RVV MC tools: `llvm-mc`, `llvm-objdump`, and FileCheck with `+v`; error checks confirm rejection when `V`/`Zve32x` is absent. Integration role: locks opcode bytes, disassembly spelling, and optional-mask-bit behavior for a simple ALU family. Study note: compare masked/unmasked encodings; the last byte changes between `...24` and `...26`, illustrating the mask-policy bit pattern used throughout the suite.
