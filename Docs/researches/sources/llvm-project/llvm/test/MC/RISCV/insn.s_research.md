# Research: sources/llvm-project/llvm/test/MC/RISCV/insn.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/insn.s`
Positive round-trip coverage for `.insn` on `riscv32`/`riscv64` with `+f`, checking both assembly printing and object disassembly. Important cases are named opcodes (`OP`, `LOAD`, `JALR`, `MADD`), all major formats (`r/i/sb/b/s/u/uj/j/r4`), relocation-bearing operands like `%lo(2048)(x7)`, and raw encodings of length 4/6/8 bytes; study this as the baseline for how LLVM canonicalizes custom encodings back into standard mnemonics.
