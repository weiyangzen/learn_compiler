# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/convert.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/convert.s`
Purpose: coverage for floating/integer vector conversion instructions, including widening (`vfwcvt*`), narrowing (`vfncvt*`), round-toward-zero variants, and float-to-float width changes. Dependencies: `+v` plus `+f` on the positive path, while negative checks expect missing `Zve32f` diagnostics. Integration role: validates a large slice of RVV FP conversion opcode space and also some overlap-sensitive encodings, including the explicit `vfncvt.xu.f.w v4, v4` self-source example. Study note: this file is useful for mapping funct6/funct3 regions for conversion opcodes because the instruction family is arranged very systematically by mnemonic suffix.
