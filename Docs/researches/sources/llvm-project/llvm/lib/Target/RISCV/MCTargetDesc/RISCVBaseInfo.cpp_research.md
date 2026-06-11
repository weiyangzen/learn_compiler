# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVBaseInfo.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVBaseInfo.cpp`
- Purpose: shared MC/backend utility implementation for RISC-V feature validation, ABI selection, generated searchable tables, compression/uncompression helpers, floating-point immediate lookup, and some printing helpers.
- Important symbols: searchable-table namespaces (`RISCVSysReg`, `RISCVInsnOpcode`, `RISCVVInversePseudosTable`, RVV pseudo tables), `RISCVABI::computeTargetABI/getTargetABI/getBPReg/getSCSPReg`, `RISCVFeatures::validate/parseFeatureBits`, `RISCVRVC::compress/uncompress`, `RISCVLoadFPImm::getLoadFPImm/getFPImm`, and `RISCVZC::printRegList`.
- Dependencies: `RISCVInstrInfo.h`, generated tables from `RISCVGenSearchableTables.inc` and `RISCVGenCompressInstEmitter.inc`, `RISCVISAInfo`, target parser, MC layer, and `APFloat/APInt`.
- Integration role: shared utility layer used across assembler, backend, and analysis code. The inverse-pseudo and segment tables are especially important for RVV consumers like MCA and instruction selection. ABI computation enforces feature/ABI compatibility early.
- Risks: this file mixes policy and lookup tables. ABI validation contains fatal usage rules for `E`/`D` combinations and default ABI inference; changes here affect user-visible diagnostics. `RISCVLoadFPImm` relies on a compact hardcoded table for legal immediate encodings and is correctness-sensitive.
- Study notes: read this as foundational target metadata glue. The generated table namespaces are central to many other files in this work item, and `RISCVFeatures::validate` plus ABI logic explain several later feature assumptions.
