# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZclsd.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZclsd.td`
- Purpose: RV32 support for compressed load/store-pair extension `Zclsd`.
- Important symbols/configuration: RV32-only pair operand classes (`GPRPairNoX0RV32`, `GPRPairCRV32`); compressed instructions `C_LDSP_RV32`, `C_SDSP_RV32`, `C_LD_RV32`, `C_SD_RV32`; aliases for zero-offset forms; matching `CompressPat`s from `LD_RV32/SD_RV32`.
- Dependencies: depends on pair-register classes defined elsewhere and on `Zilsd`’s RV32 `LD_RV32/SD_RV32` instructions.
- Integration role: adds compressed encodings on top of RV32 load/store-pair operations, including SP-relative and compressed-register-addressed forms.
- Risks: overlap decoder namespace and pair-register parsing make this sensitive to operand-class consistency with `Zilsd`.
- Study notes: this file is best read together with `RISCVInstrInfoZilsd.td`; it is the compressed front-end to those pair ops.
