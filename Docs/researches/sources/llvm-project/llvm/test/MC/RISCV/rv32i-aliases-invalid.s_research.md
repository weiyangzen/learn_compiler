# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32i-aliases-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32i-aliases-invalid.s`
Negative alias test for base RV32 pseudo-instructions (`li`, `la`, `lla`, shifts, `negw`/`sext.w`/`zext.w`) and malformed immediates/symbol forms. It is valuable because it exercises pseudo-parser constraints rather than raw opcode parsing; study note: many checks distinguish “bare symbol” acceptance from relocation-decorated operands.
