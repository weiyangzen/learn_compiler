# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetMachine.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetMachine.h`
Declares the XCore target machine wrapper over `CodeGenTargetMachineImpl`. Important members are the owned `TargetLoweringObjectFile` and single `XCoreSubtarget`, plus overrides for subtarget lookup, pass config creation, TTI, object-file lowering, and per-function info allocation. It depends on `XCoreSubtarget`, `TargetTransformInfo`, and standard target-machine APIs. Study note: there is no per-function subtarget variation visible here; both `getSubtargetImpl` overloads return the same object.
