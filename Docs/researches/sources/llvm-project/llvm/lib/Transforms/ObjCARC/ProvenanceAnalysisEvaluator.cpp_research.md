# Research: sources/llvm-project/llvm/lib/Transforms/ObjCARC/ProvenanceAnalysisEvaluator.cpp

Source group: `group-006670-1527e9e33654`
Grouped report: `Docs/researches/groups/group-006670-1527e9e33654_research.md`

## `sources/llvm-project/llvm/lib/Transforms/ObjCARC/ProvenanceAnalysisEvaluator.cpp`
- Purpose: evaluation/debugging pass that prints pairwise provenance relationships among named pointer values in a function.
- Important symbols: `getName` strips the `\1` prefix from symbol names; `insertIfNamed` filters to named pointer-typed values; `PAEvalPass::run` builds a `SetVector<Value *>`, instantiates `ProvenanceAnalysis`, and emits results to `errs()`.
- Dependencies: consumes `AAManager` from the new pass manager and the `ProvenanceAnalysis` utility.
- Integration role: diagnostic/testing aid rather than optimization; returns `PreservedAnalyses::all()`.
- Risks/study notes: complexity is quadratic in the number of named pointer values, and output is only useful when IR names are preserved. It does not mutate IR or cache results across functions.
