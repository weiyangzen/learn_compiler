# Research: sources/llvm-project/llvm/unittests/Transforms/Instrumentation/MemProfUseTest.cpp

Source group: `group-007268-f58f5881dc01`
Grouped report: `Docs/researches/groups/group-007268-f58f5881dc01_research.md`

## `sources/llvm-project/llvm/unittests/Transforms/Instrumentation/MemProfUseTest.cpp`
Purpose: tests MemProf IR call extraction and profile-callsite “undrifting” logic.

Important symbols: `extractCallsFromIR`, `computeUndriftMap`, `MemInfoBlock`, `IndexedMemProfRecord`, `InstrProfWriter`, `IndexedInstrProfReader`, `getHotColdSchema`, and GUID helpers. The tests use debug locations heavily to verify callsite ordering, inline-stack caller/callee attribution, builtin `new` special handling, and remapping between stale profile locations and current IR.

Dependencies/integration: depends on `MemProfUse.h`, `TargetLibraryInfo`, profile-data readers/writers, `MemProf` schemas, gmock matchers, and parsed IR with debug metadata. Integration role is important: these helpers bridge source/IR callsite locations with recorded MemProf data.

Risks: behavior is extremely sensitive to debug-location interpretation, inline attribution, and library-call classification. The tests encode location deltas in “logical source lines” rather than raw IR line numbers, so changes in location normalization can break them.

Study notes: `ExtractDirectCallsFromIRInline` is the clearest explanation of how inline frames become separate caller GUID entries. `ComputeUndriftingMap` is the key ABI-ish/profile-compatibility test: it shows how old profile callsites are matched to edited source locations when callees still align.
