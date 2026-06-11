# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZicbo.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZicbo.td`
- Purpose: defines cache-management operations (`Zicbom`, `Zicboz`) and assembler-visible prefetch hints (`Zicbop`-style).
- Important symbols/configuration: shifted immediate `simm12_lsb00000`; templates `CBO_r` and `Prefetch_ri`; instructions `CBO_CLEAN/FLUSH/INVAL/ZERO`, plus always-available `PREFETCH_I/R/W`; `AddrRegImmLsb00000` complex pattern for prefetch lowering.
- Dependencies: uses misc-mem and repurposed `OP_IMM` encodings; prefetch patterns are disabled by `NoVendorXMIPSCBOP`.
- Integration role: gives both explicit cache-op mnemonics and lowering from generic LLVM `prefetch` intrinsic to standardized RISC-V prefetch hints.
- Risks: `Prefetch_ri` is declared as `RVInstS` but with custom field layout (`Format = InstFormatOther`), so it is easy to misunderstand if editing based on ordinary S-type assumptions.
- Study notes: the comment about prefetch availability without `Zicbop` is the main policy detail.
