# Research: sources/llvm-project/llvm/unittests/Analysis/FunctionPropertiesAnalysisTest.cpp

Source group: `group-007226-df25b03a6d9c`
Grouped report: `Docs/researches/groups/group-007226-df25b03a6d9c_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/FunctionPropertiesAnalysisTest.cpp`
Purpose: large validation suite for `FunctionPropertiesInfo` and incremental `FunctionPropertiesUpdater`, including detailed metrics, IR2Vec embeddings, and inlining-induced updates.

- Important symbols: fixture `FunctionPropertiesAnalysisTest`, `buildFPI`, `invalidate`, `FunctionPropertiesUpdater`, CLI flags `EnableDetailedFunctionProperties`, `BigBasicBlockInstructionThreshold`, `MediumBasicBlockInstrutionThreshold`, and IR2Vec weights `OpcWeight`, `TypeWeight`, `ArgWeight`.
- Dependencies: `FunctionPropertiesAnalysis`, `IR2Vec`, `LoopInfo`, `DominatorTree`, `PassBuilder`, `InlineFunction`, `PassInstrumentationAnalysis`; fixture seeds dummy IR2Vec vocab through `IR2VecVocabAnalysis`.
- Integration role: checks baseline metrics, detailed block/instruction/operand/call-return counters, loop metrics, critical edges, vector-return counts, and most importantly whether incremental updater results after inlining match full recomputation.
- Risks: tests mutate global `cl::opt` settings and IR2Vec weights; fixture restores weights in `TearDown`, but similar real tests must guard global option leakage. Some external declarations for thresholds are typed as `cl::opt<bool>` in this file, which is notable when interpreting threshold-related assertions.
- Study notes: the strongest signal is that `FunctionPropertiesUpdater::finishAndTest(FAM)` is repeatedly compared against recomputed `FunctionPropertiesInfo`, making this file a spec for safe incremental maintenance across many CFG/EH/inlining edge cases.
