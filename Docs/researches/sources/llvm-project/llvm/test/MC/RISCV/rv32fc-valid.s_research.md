# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32fc-valid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32fc-valid.s`
Positive RV32 compressed-single test covering `c.flwsp`, `c.fswsp`, `c.flw`, and `c.fsw` under `+c,+f` and `+zcf,+f`, plus missing-extension and wrong-XLEN diagnostics. Important configuration is the paired `CHECK-ASM`/`CHECK-ASM-AND-OBJ` prefixes; study note: the FIXME documents known misleading RV64FC diagnostics.
