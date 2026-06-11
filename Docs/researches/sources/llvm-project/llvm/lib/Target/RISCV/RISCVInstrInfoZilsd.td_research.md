# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZilsd.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZilsd.td`
- Purpose: defines RV32 load/store-pair extension `Zilsd`.
- Important symbols/configuration: SDNodes `riscv_ld_rv32`/`riscv_st_rv32`; real instructions `LD_RV32`, `SD_RV32`; pseudos for ordinary syntax and optimizer-facing split-register variants `PseudoLD_RV32_OPT` / `PseudoSD_RV32_OPT`; zero-offset aliases.
- Dependencies: uses `GPRPairRV32` register class defined elsewhere and standard load/store templates.
- Integration role: introduces 64-bit memory pair operations for RV32 targets, then serves as the uncompressed base for `Zclsd`.
- Risks: file exposes pair-register semantics but not lowering patterns here; any consumer must coordinate register-pair ordering with parser/MC code outside this snippet.
- Study notes: the optimizer pseudos suggest later passes may recognize or form pair ops from separate registers, but that logic is not shown here.
