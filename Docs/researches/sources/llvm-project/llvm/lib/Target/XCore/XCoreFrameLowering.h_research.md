# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameLowering.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreFrameLowering.h`
Declares `XCoreFrameLowering`, the target `TargetFrameLowering` subclass.

It exposes prologue/epilogue emission, callee-save spill/restore hooks, call-frame pseudo elimination, callee-save determination, pre-finalization scavenger setup, `stackSlotSize() == 4`, and `hasFPImpl`. Integration role: ABI frame contract surface for the rest of the backend.

Study note: the header makes clear that XCore owns its own spill/restore and call-frame pseudo lowering rather than using default implementations.
