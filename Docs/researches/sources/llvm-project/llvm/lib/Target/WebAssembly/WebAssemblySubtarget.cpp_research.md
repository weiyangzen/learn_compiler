# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySubtarget.cpp

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySubtarget.cpp`
Purpose: implements WebAssembly subtarget initialization, feature dependency normalization, and GlobalISel support object construction.

Important symbols/configuration:
- `initializeSubtargetDependencies(StringRef CPU, StringRef FS)`
- Constructor builds `InstrInfo`, `TLInfo`, `CallLoweringInfo`, `Legalizer`, `RegBankInfo`, `InstSelector`
- `enableAtomicExpand`, `enableMachineScheduler`, `useAA`, GlobalISel getter methods
- Auto-generated subtarget tables via `WebAssemblyGenSubtargetInfo.inc`

Dependencies:
- Generated subtarget parser `ParseSubtargetFeatures`
- WebAssembly GISel components: `WebAssemblyCallLowering`, `WebAssemblyLegalizerInfo`, `WebAssemblyRegisterBankInfo`
- `WebAssemblyTargetMachine` for instruction selector construction

Integration role:
- Normalizes feature implications after parsing feature strings:
  - `bulk-memory => bulk-memory-opt`
  - `gc => reference-types`
  - `reference-types => call-indirect-overlong`
- Acts as the per-feature-set backend capability object used by lowering, isel, scheduling policy, and TTI.

Risks:
- Feature implication logic mutates the feature bitset after parse; any missing implication here can desynchronize boolean fields and `MCSubtargetInfo` bits.
- Machine scheduler is hard-disabled; performance tradeoffs are encoded here, not derived from cost models.
- `enableAtomicExpand` flips behavior entirely based on `hasAtomics()`.

Study notes:
- This file is the concrete bridge between tblgen-generated feature parsing and hand-written WebAssembly backend policy.
- Subtarget construction eagerly prepares both SelectionDAG and GlobalISel plumbing.
