# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kSubtarget.h

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kSubtarget.h`
Declares subtarget feature queries, relocation classifiers, jump-table policy, and accessors for all major target components. Important state includes `SubtargetKind`, optional `FPUKind`, `UserReservedRegister`, itinerary data, stack alignment, and the owned `InstrInfo`, `FrameLowering`, `TLInfo`, SelectionDAG, and GlobalISel components. Study note: many backend decisions branch on `atLeastM68020()` and PIC/code-model state, so this header is the high-level policy surface for the target.
