# Research: sources/llvm-project/llvm/lib/Target/VE/VESubtarget.cpp

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VESubtarget.cpp`
- Purpose: initializes VE subtarget state and exposes subtarget services.
- Important symbols/configuration: `initializeSubtargetDependencies` defaults `EnableVPU = false`, normalizes empty CPU to `"generic"`, and calls generated `ParseSubtargetFeatures`; constructor builds `InstrInfo`, `TLInfo`, `FrameLowering`, and `TSInfo`; `getAdjustedFrameSize` adds RSA size and stack alignment; machine scheduler is enabled.
- Dependencies/integration: depends on generated subtarget info, `VESelectionDAGInfo`, `VEFrameLowering`, and `VETargetLowering`; owned by `VETargetMachine`.
- Risks/study notes: VPU/vector support is feature-gated and off by default here; frame-size adjustment bakes in ABI knowledge via `getRsaSize()` from the header.
