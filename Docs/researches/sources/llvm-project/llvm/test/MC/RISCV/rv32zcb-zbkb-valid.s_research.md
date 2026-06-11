# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32zcb-zbkb-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32zcb-zbkb-valid.s`
Cross-extension positive test proving `pack s0, s0, zero` compresses to `c.zext.h s0` only when `Zbb` and `Zcb` are enabled with `Zbkb`. Integration role is feature-interaction coverage rather than standalone opcode testing.
