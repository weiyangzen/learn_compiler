# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32c-only-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32c-only-valid.s`
Positive RV32C-only encoding/disassembly test for `c.jal`, `c.addi`, `c.addi16sp`, and raw `.insn` compressed branch/jump forms. Dependencies are `llvm-mc`, `llvm-objdump`, `FileCheck`, and extension gating (`+c`, missing `C`/`Zca`, wrong XLEN); useful study note is the explicit contrast between assembler-relative immediates and objdump absolute target printing.
