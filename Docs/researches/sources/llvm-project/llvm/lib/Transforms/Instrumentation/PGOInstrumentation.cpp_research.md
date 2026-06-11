# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOInstrumentation.cpp`
- Purpose: main IR-level PGO implementation for both profile generation and profile use. It instruments CFG/select/value-profile sites, computes CFG hashes, reads indexed profiles back, reconstructs counts on MST edges, and emits branch/value metadata.
- Important configuration: large hidden option surface controls profile files/remapping, value profiling, memop/select instrumentation, COMDAT renaming, entry/loop instrumentation, coverage/temporal modes, cold-only instrumentation, BFI verification, and view/debug dumping. `PGOInstrumentationType` switches between regular FDO, CSFDO, and context-profile instrumentation behavior.
- Important symbols: `FunctionInstrumenter`, `FuncPGOInstrumentation`, `PGOEdge`/`PGOBBInfo`, `PGOUseFunc`, `PGOUseEdge`/`PGOUseBBInfo`, `SelectInstVisitor`, `createIRLevelProfileFlagVar`, `annotateAllFunctions`, `InstrumentAllFunctions`, and exported helpers `setProfMetadata` / `setIrrLoopHeaderMetadata`.
- Dependencies/integration: deeply tied to `CFGMST`, `ValueProfileCollector`, `InstrProf` reader/writer concepts, `TargetLibraryInfo`, `BFI/BPI/LI`, `ProfileSummaryAnalysis`, module globals/COMDATs, and IR intrinsics like `instrprof_increment`, `instrprof_value_profile`, `instrprof_callsite`, `instrprof_cover`, `instrprof_timestamp`.
- Key behavior: generation chooses instrumentation points from an MST or block-coverage inference, injects counters and optional value profiling; use-mode reads indexed profiles, handles mismatches/missing data, reconstructs missing edge/BB counts, sets branch weights/select weights/value-site metadata, marks hot/cold functions, and can verify/fix counts against recomputed BFI.
- Risks/limitations: correctness depends on exact CFG hash stability and pass ordering; many heuristics/skip conditions can silently drop instrumentation; COMDAT renaming only handles narrow cases; stale profiles surface as warnings plus `instr_prof_hash_mismatch` metadata. This file is the central PGO control plane for the directory.
