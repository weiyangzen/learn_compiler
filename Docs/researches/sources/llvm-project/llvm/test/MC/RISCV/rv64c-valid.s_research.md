# Research: sources/llvm-project/llvm/test/MC/RISCV/rv64c-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv64c-valid.s`
Positive RV64 compressed suite covering `c.ldsp/c.sdsp/c.ld/c.sd`, `c.subw/c.addw`, `c.addiw`, and shift-immediate boundaries, with missing-extension and wrong-XLEN diagnostics. Study note: `CHECK-NO-RV64` for load/store pair forms ties RV64 compressed load/store to `Zclsd`.
