# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVZilsdOptimizer.cpp

Source group: `group-006578-f79d87ec7df7`
Grouped report: `Docs/researches/groups/group-006578-f79d87ec7df7_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVZilsdOptimizer.cpp`
- Purpose: pre-register-allocation RV32+Zilsd optimization pass that reschedules `LW`/`SW` pairs and replaces them with `PseudoLD_RV32_OPT` / `PseudoSD_RV32_OPT`, setting register-pair hints for later allocation.
- Key symbols: `RISCVPreAllocZilsdOpt`, `MemoryOffsetKind`, `getMemoryOpOffset`, `canFormLdSdPair`, `isSafeToMove`, `rescheduleOps`, `rescheduleLoadStoreInstrs`; flags/statistics include `DisableZilsdOpt`, `MaxRescheduleDistance`, `NumLDFormed`, `NumSDFormed`.
- Dependencies/integration: uses `AAResultsWrapperPass`, `MachineDominatorTreeWrapperPass`, `MachineRegisterInfo`, `MachineInstrBuilder`, `RISCVRegisterInfo` hint enums, and subtarget alignment policy via `getZilsdAlign()`.
- Risks/study notes: only handles simple `LW`/`SW` with one MMO and conservative alias/motion checks; correctness hinges on offset-kind matching, alignment, duplicate base+offset window splitting, and pre-RA register pairing. The comment says post-RA cleanup lives elsewhere.
