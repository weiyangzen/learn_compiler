# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreRegisterInfo.h

Source group: `group-006637-3203cf84a21b`
Grouped report: `Docs/researches/groups/group-006637-3203cf84a21b_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreRegisterInfo.h`
Declares XCore’s `TargetRegisterInfo` specialization. Important overrides are `getCalleeSavedRegs`, `getReservedRegs`, `requiresRegisterScavenging`, `eliminateFrameIndex`, `getFrameRegister`, and the static `needsFrameMoves`. It depends on generated register enums/info from `XCoreGenRegisterInfo.inc` and is consumed through `XCoreInstrInfo::getRegisterInfo()`. Study note: the header is small because most target complexity lives in frame-index elimination rather than custom allocation policy APIs.
