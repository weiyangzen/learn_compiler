# Research: sources/llvm-project/llvm/lib/Target/VE/VESubtarget.h

Source group: `group-006602-31865674f3ab`
Grouped report: `Docs/researches/groups/group-006602-31865674f3ab_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VESubtarget.h`
- Purpose: declares VE subtarget state, feature bits, and accessors for major backend components.
- Important symbols/configuration: stores `EnableVPU`, `InstrInfo`, `TLInfo`, `TSInfo`, `FrameLowering`, `TargetTriple`; exposes `getAdjustedFrameSize`, `getRsaSize()` returning `176`, and `isTargetLinux()`.
- Dependencies/integration: central per-target-machine bundle consumed across VE codegen.
- Risks/study notes: only one feature field is visible here, so more detailed feature modeling is likely generated; `getRsaSize()` is hardcoded and should be treated as ABI policy, not an arbitrary constant.
