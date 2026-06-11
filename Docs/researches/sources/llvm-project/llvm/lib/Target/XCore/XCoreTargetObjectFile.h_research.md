# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetObjectFile.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetObjectFile.h`
Declares the XCore ELF object-file lowering class and the `CodeModelLargeSize` threshold constant. Important overrides are section initialization, explicit-section handling, global-section selection, and constant-section selection. It depends on `TargetLoweringObjectFileELF` and is owned by `XCoreTargetMachine`. Study note: the header makes the target’s sectioning strategy explicit: “large” is a target-local policy knob, not a generic LLVM concept.
