# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcisls-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcisls-valid.s`
Positive encoding/disassembly coverage for scaled byte/half/word loads and stores. It samples all major mnemonics with legal base/index/scale combinations, including stores using `x0` as data in one case. Integration role is proof that the custom scaled-address encoding tables round-trip. Risk: no aliasing or relocation behavior is involved. Study note: this is a pure addressing-mode extension, and the valid file is the easiest place to see operand ordering.
