# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.h

Source group: `group-006573-1a04bdb64304`
Grouped report: `Docs/researches/groups/group-006573-1a04bdb64304_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVRegisterInfo.h`
- Purpose/integration: declaration surface for `RISCVRegisterInfo` and compact metadata helpers for vector register-class TSFlags and Zilsd register-pair hint kinds.
- Key symbols/config: `RISCVRI` namespace exposes TSFlag bit layout (`IsVRegClass`, `VLMul`, `NF`) plus `RegPairOdd`/`RegPairEven`; class declares all override points implemented in the `.cpp`.
- Study notes/risks: this header defines the contract used throughout backend frame lowering and regalloc. The TSFlag encoding must stay synchronized with TableGen register-class definitions in `RISCVRegisterInfo.td`.
