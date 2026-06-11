# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreSubtarget.cpp

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreSubtarget.cpp`
Constructs the XCore subtarget bundle. The constructor initializes the generated subtarget base plus owned `InstrInfo`, `FrameLowering`, and `TLInfo`, using the same CPU string for both CPU and TuneCPU. It depends on `XCoreGenSubtargetInfo.inc` and `TargetRegistry` plumbing, and it is the object all later target components query for XCore-specific services. Study note: no custom feature parsing logic appears here beyond the generated base.
