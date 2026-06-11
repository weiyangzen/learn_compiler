# Research: sources/llvm-project/llvm/unittests/Analysis/CtxProfAnalysisTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/CtxProfAnalysisTest.cpp`
Purpose: verifies `CtxProfAnalysis` helpers recover instrumentation IDs inserted by context-sensitive PGO instrumentation.

- Important symbols: fixture `CtxProfAnalysisTest`, `PGOInstrumentationGen(PGOInstrumentationType::CTXPROF)`, `CtxProfAnalysis::getCallsiteInstrumentation`, `CtxProfAnalysis::getBBInstrumentation`.
- Dependencies: full pass-manager stack via `PassBuilder`, `ModuleAnalysisManager`, `FunctionAnalysisManager`, `CGSCCAnalysisManager`, `LoopAnalysisManager`, plus `PGOInstrumentation`.
- Integration role: checks that instrumented callsites in `foo` receive IDs `0,1`, inline asm callsites are ignored, non-instrumented callsites return `nullptr`, and only selected basic blocks expose BB instrumentation IDs.
- Risks: behavior depends on the exact instrumentation pass shape; if PGO insertion changes intrinsic placement or numbering policy, these tests will need synchronized updates.
- Study notes: the test IR includes direct calls, indirect calls, entrypoints, and inline asm specifically to distinguish supported vs unsupported callsite instrumentation lookups.
