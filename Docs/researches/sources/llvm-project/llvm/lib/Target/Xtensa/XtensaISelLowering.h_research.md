# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelLowering.h

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelLowering.h`
- Declares the Xtensa `TargetLowering` specialization and all custom-lowering entry points.
- Key API areas: constraint handling for inline asm, formal args/calls/returns, custom operation lowering, atomic expansion policy, custom inserter dispatch, and helper methods for address-like lowering and multiword shifts.
- Dependencies: LLVM `TargetLowering`, `SelectionDAG`, `CallingConvLower`.
- Integration role: defines the public surface consumed by legalizer/isel; the `.cpp` file provides the target’s main lowering semantics.
- Study note: method list maps closely to the non-TableGen backend responsibilities; useful as an index before reading the implementation.
