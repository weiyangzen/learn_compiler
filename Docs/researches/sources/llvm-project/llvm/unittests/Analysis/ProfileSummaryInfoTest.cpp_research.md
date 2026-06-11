# Research: sources/llvm-project/llvm/unittests/Analysis/ProfileSummaryInfoTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/ProfileSummaryInfoTest.cpp`
- Purpose: validates `ProfileSummaryInfo` behavior for no-profile, instrumentation-profile, sample-profile, and partial-sample-profile cases, including percentile-based hot/cold classification and working-set heuristics.
- Important symbols: fixture helpers `buildPSI`, `buildBFI`, and `makeLLVMModule`; APIs under test include `hasProfileSummary`, `hasSampleProfile`, `hasInstrumentationProfile`, `hasPartialSampleProfile`, `isHotCount`, `isColdCount`, `is{Hot,Cold}Block`, `is{Hot,Cold}BlockNthPercentile`, `isHotCallSite`, `isFunctionEntryHot`, and `has{Large,Huge}WorkingSetSize`.
- Dependencies/configuration: constructs profile-summary metadata directly in IR module flags and branch weights, then derives `BranchProbabilityInfo`, `DominatorTree`, `LoopInfo`, and `BlockFrequencyInfo`. It mutates global option `ScalePartialSampleProfileWorkingSetSize`.
- Integration role: locks down how profile metadata feeds optimization heuristics at function, block, and callsite granularity, and how sample-profile partiality changes working-set interpretation.
- Risks: hand-built metadata strings are dense and easy to mis-edit. Tests with missing function entry counts explicitly document “return false” behavior, which downstream users must not misinterpret as “cold”.
- Study notes: `InstrProf` vs `SampleProf` shows a key semantic split: instrumented profiles ignore callsite `MD_prof` for hotness, while sample-profile hot callsites can be derived from attached metadata even when BFI alone is insufficient.
