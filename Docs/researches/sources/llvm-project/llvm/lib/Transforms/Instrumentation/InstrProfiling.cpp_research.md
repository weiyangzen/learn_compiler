# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/InstrProfiling.cpp

Source group: `group-006666-6b9e9613a8ba`
Grouped report: `Docs/researches/groups/group-006666-6b9e9613a8ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/InstrProfiling.cpp`
Purpose: lowers frontend `instrprof_*` intrinsics into concrete counters, coverage bytes, value-profiling runtime calls, MC/DC bitmaps, registration hooks, and profile metadata sections.

Important symbols/configuration:
- Major flags: `ProfileCorrelate`, `RuntimeCounterRelocation`, `ValueProfileStaticAlloc`, `AtomicCounterUpdateAll`, `AtomicCounterUpdatePromoted`, `AtomicFirstCounter`, `ConditionalCounterUpdate`, `DoCounterPromotion`, `SampledInstr`, `SampledInstrPeriod`, `SampledInstrBurstDuration`.
- `InstrLowerer` is the main lowering engine; `lower()` orchestrates per-function lowering plus module section/runtime emission.
- `PerFunctionProfileData` tracks counters, data vars, bitmaps, and value-site counts per function name global.
- Counter promotion helpers: `PGOCounterPromoterHelper` and `PGOCounterPromoter`.
- Sampling support is explicit in `doSampling()` and `createProfileSamplingVar()`.

Dependencies/integration:
- Uses `InstrProf` section/layout macros from `InstrProfData.inc` to construct ABI-stable profiling globals.
- Depends on `TargetLibraryInfo`, `LoopInfo`, `DominatorTree`, `BranchProbabilityInfo`, `BlockFrequencyInfo`, `SSAUpdater`, and `ModuleUtils`.
- Emits runtime-facing globals/functions such as profile data/counter/name sections, registration functions, runtime hook variable, and init ctor.
- Supports value profiling and vtable profiling, plus profile correlation modes (`NONE`, `DEBUG_INFO`, `BINARY`).

Risks:
- Runtime relocation behavior is target-sensitive and disabled on Mach-O; address computation paths differ for counters vs bitmaps.
- Sampling rewrites CFG around every intrinsic; interaction with promotion and later passes is intentional but nontrivial.
- Counter/data linkage/comdat handling is full of object-format conditionals; correctness depends on ELF/COFF/Mach-O/XCOFF/NVPTX nuances.
- Value profiling is explicitly unsupported with lightweight correlation modes in visible code paths.
- `createDataVariable()` contains many ABI assumptions about relative pointers, section reachability, and whether profile data is referenced by code.

Study notes:
- The visible code splits work into two layers: per-intrinsic lowering (`lowerIncrement`, `lowerCover`, `lowerValueProfileInst`, `lowerMCDCTestVectorBitmapUpdate`) and module materialization (`emitVNodes`, `emitNameData`, `emitRegistration`, `emitInitialization`).
- Counter promotion is loop-based load/store hoisting after lowering, not during intrinsic expansion.
- Coverage counters use byte arrays initialized to all ones, then store zero on execution; regular PGO counters use `i64` arrays.
- `setupProfileSection()` plus `maybeSetComdat()` are key to understanding how profiling metadata survives linker GC and COMDAT deduplication across formats.
