# Research: sources/llvm-project/llvm/lib/Target/XCore/TargetInfo/XCoreTargetInfo.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/TargetInfo/XCoreTargetInfo.h`
Declares the `Target &getTheXCoreTarget()` accessor.

Integration role: shared declaration for registration sites across target-info, MC, asm printer, and disassembler. Study note: this is simple glue, but it centralizes the singleton target handle.
