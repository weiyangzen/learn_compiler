# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64p-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64p-valid.s`
Large opcode matrix for RV64 experimental `P`, covering scalar, packed, saturating, widening, multiply-accumulate, compare/min/max, packing/unpacking, clipping, and immediate forms with exact encodings. It depends on `+experimental-p` and round-trips through objdump; integration role is broad assembler/disassembler coverage, but risk remains around maintainability because the file is exhaustive in breadth yet light on explanatory grouping and negative edge cases.
