# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreMachineFunctionInfo.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreMachineFunctionInfo.cpp`
Implements XCore-specific per-`MachineFunction` state management, mainly spill-slot allocation and large-frame heuristics. Important behavior includes `isLargeFrame()` with the emulator-oriented `0xf000` threshold, `createLRSpillSlot()` with a fixed offset 0 for non-varargs to enable `entsp`/`retsp`, and separate FP/EH spill-slot allocation. It depends on `MachineFrameInfo`, `TargetRegisterInfo`, and the XCore register class definitions, and it feeds later frame lowering / register scavenging decisions. Risk/study note: `CachedEStackSize` is mutable cached state, so readers should note when frame size becomes stable.
