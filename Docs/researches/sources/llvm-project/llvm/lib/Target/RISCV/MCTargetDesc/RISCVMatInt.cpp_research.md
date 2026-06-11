# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMatInt.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMatInt.cpp`
Implements integer materialization synthesis and cost modeling. `generateInstSeqImpl` recursively builds optimal-ish sequences using base ISA plus many feature-specific shortcuts (`BSETI/BCLRI`, Qualcomm `QC_LI/QC_E_LI`, P extension `PLI/PLUI`, Zba `SLLI_UW/ADD_UW/SH*ADD`, Zbb/XTHead rotate tricks, PACK-based duplication, trailing-zero/leading-zero optimizations), while `getIntMatCost` estimates instruction/compression cost and `generateMCInstSeq` turns abstract `InstSeq` into `MCInst`s. Dependencies are `RISCVMCTargetDesc.h`, `APInt`, `MCSubtargetInfo`, and math helpers; integration role spans both MC and codegen constant lowering. Main study note is heuristic layering: correctness is hard requirements, but many branches are code-size/cost heuristics that may trade optimality for simplicity.
