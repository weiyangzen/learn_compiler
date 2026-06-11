# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSubtarget.cpp

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSubtarget.cpp`
Purpose: implementation of per-function subtarget initialization, feature/tune resolution, scheduler policy choices, and a set of target capability queries used across codegen.

Important symbols/configuration: command-line options control AA usage, constant-pool behavior, max integer-build cost, jump-table threshold override, RVV fixed-length LMUL cap, and vendor MIPS-style optimizations. `initializeSubtargetDependencies` normalizes default CPU/TuneCPU, loads `TuneInfo`, parses features, applies `updateCZceFeatureImplications`, resyncs compressed-feature flags, computes ABI, and validates features. Constructor wires `FrameLowering`, `InstrInfo`, `TLInfo`, and creates `RISCVSelectionDAGInfo`.

Dependencies: relies on generated subtarget and macro-fusion tables, `RISCVTuneInfoTable`, `RISCVABI`, `RISCVFeatures::validate`, and many codegen components (`CallLowering`, `InstructionSelector`, `LegalizerInfo`, register bank info). Scheduler methods depend on `SchedMachineModel`.

Integration role: this is the runtime subtarget object backing most target queries during instruction selection, legalization, scheduling, and MI passes. Methods like `getMaxBuildIntsCost`, `useRVVForFixedLengthVectors`, `enableMachinePipeliner`, and `overrideSchedPolicy` feed directly into cost models and pass behavior.

Risks: some options use global `cl::opt`, so behavior can shift externally without IR-visible changes. `getMaxRVVVectorSizeInBits`/`getMinRVVVectorSizeInBits` fatal on command-line values conflicting with `ZvlLen`. `useMIPSLoadStorePairs` and `useMIPSCCMovInsn` are vendor-specific toggles hidden behind unusual naming.

Study notes: key concepts are the split between architectural features and tune info, the lazy construction of GlobalISel helpers, and how scheduler policy deliberately enables bidirectional scheduling plus pressure tracking by default.
