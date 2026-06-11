# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64zbkb-valid.s

Source group: `group-006938-f2221a87f28e`
Grouped report: `Docs/researches/groups/group-006938-f2221a87f28e_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64zbkb-valid.s`
Valid RV64 `Zbkb` coverage for `rev8`, rotate instructions, `packw`, and the RV64-vs-RV32 encoding distinction behind `zext.h` (`packw rd, rs, zero` vs `pack`). Important study note: this file explicitly documents cross-XLEN mnemonic/encoding reuse.
