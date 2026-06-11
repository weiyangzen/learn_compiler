# Research: sources/llvm-project/llvm/utils/TableGen/Basic/RuntimeLibcalls.h

Source group: `group-007274-58ff72d48b92`
Grouped report: `Docs/researches/groups/group-007274-58ff72d48b92_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Basic/RuntimeLibcalls.h`
- Purpose: declarations for runtime-libcall metadata wrappers and predicate utilities shared by the emitter.
- Important symbols: `AvailabilityPredicate`, `LibcallPredicateExpander`, `RuntimeLibcall`, `RuntimeLibcallImpl`, `LibcallsWithCC`, `RuntimeLibcalls`.
- Dependencies/integration/risk/study notes: wraps raw `Record` access behind emit helpers like `emitEnumEntry`, `emitSetImplCall`, `emitTableEntry`; `RuntimeLibcallImpl::emitSetCallingConv` is a stub here, so calling-convention behavior is handled elsewhere; study focus should be on enum/value ownership and the record-to-wrapper maps that the emitter later relies on.
