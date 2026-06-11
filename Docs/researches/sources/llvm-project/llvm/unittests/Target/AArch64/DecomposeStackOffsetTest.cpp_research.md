# Research: sources/llvm-project/llvm/unittests/Target/AArch64/DecomposeStackOffsetTest.cpp

Source group: `group-007264-958a6cbc09a4`
Grouped report: `Docs/researches/groups/group-007264-958a6cbc09a4_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/DecomposeStackOffsetTest.cpp`
- Purpose: validates `AArch64InstrInfo::decomposeStackOffsetForFrameOffsets` for mixtures of fixed and scalable stack offsets.
- Important symbols/config: uses `StackOffset::getFixed` and `StackOffset::getScalable`; checks decomposition into `ByteSized`, `PLSized`, and `VLSized` pieces corresponding to ordinary bytes, `ADDPL`, and `ADDVL`-materializable components.
- Dependencies/integration: directly targets frame-offset lowering policy in AArch64 instruction info, especially SVE/SME scalable-stack addressing.
- Risks/study notes: test encodes heuristic behavior, not just arithmetic correctness; especially important are cases where scalable bytes are folded into `PLSized` versus split across `VLSized` and `PLSized`.
