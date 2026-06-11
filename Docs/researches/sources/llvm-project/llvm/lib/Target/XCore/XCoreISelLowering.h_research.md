# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreISelLowering.h

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreISelLowering.h`
Declares `XCoreTargetLowering` and its custom lowering/combining interface.

It exposes overrides for operation lowering, result replacement, custom inserter support, legal addressing modes, inline-asm constraints, known-bits inference, formal-arg/call/return lowering, and fixed exception registers (`R0`/`R1`). Private helpers mirror the many lowering paths implemented in the `.cpp`.

Integration role: this header defines the backend’s lowering surface and makes explicit which operations are target-owned. Study note: the declared helpers map closely to the backend’s major responsibilities, so it is a good index before reading the implementation.
