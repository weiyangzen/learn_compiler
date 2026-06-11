# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcSubtarget.h

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcSubtarget.h`
Purpose: declares the SPARC `TargetSubtargetInfo` subclass and its owned backend components.

Important symbols/configuration: stores a `ReserveRegister` bitvector, generated boolean feature fields via `GET_SUBTARGETINFO_MACRO`, and owned `InstrInfo`, `TLInfo`, `TSInfo`, `FrameLowering`. Exposes getters for all major target hooks, `ParseSubtargetFeatures`, `initializeSubtargetDependencies`, `getStackPointerBias`, `isRegisterReserved`, and `getAdjustedFrameSize`.

Dependencies/integration: central glue point between generated feature bits, instruction info, lowering, scheduling, and register reservation. `getStackPointerBias` documents the 64-bit biased stack convention (`2047`).

Risks: `ReserveRegister` is visible to register info but no mutators are shown here beyond subtarget initialization; any hidden writers elsewhere become important. Generated feature fields are raw booleans, so manual post-processing in `.cpp` must remain consistent.

Study notes: this header is the map of SPARC backend ownership. It is worth pairing with `SparcInstrInfo.td` predicate names and `SparcRegisterInfo.cpp` reservation checks.
