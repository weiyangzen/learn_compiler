# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetTransformInfo.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreTargetTransformInfo.h`
Provides the XCore-specific `TargetTransformInfo` implementation. The only visible specialization is `getNumberOfRegisters`, which reports 12 scalar registers and 0 vector registers. It depends on `BasicTTIImplBase`, `XCoreTargetMachine`, and `XCoreTargetLowering`, and is returned by `XCoreTargetMachine::getTargetTransformInfo`. Risk/study note: this is a very sparse TTI implementation, so most optimization cost modeling falls back to generic behavior.
