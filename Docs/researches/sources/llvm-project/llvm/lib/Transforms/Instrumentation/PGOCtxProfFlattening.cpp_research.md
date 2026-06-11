# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOCtxProfFlattening.cpp

Source group: `group-006668-2b85f6f703df`
Grouped report: `Docs/researches/groups/group-006668-2b85f6f703df_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/PGOCtxProfFlattening.cpp`
- Purpose: post-IPO contextual-PGO lowering pass that flattens per-context counters into per-function raw counters, then converts them to standard `MD_prof` entry counts, branch weights, and indirect-call value metadata.
- Important symbols: `assignProfileData`, `clearColdFunctionProfile`, `removeInstrumentation`, `annotateIndirectCall(s)`, and `PGOCtxProfFlatteningPass::run`. `ProfileAnnotator` materializes select/branch metadata from flattened counter arrays.
- Dependencies/integration: consumes `CtxProfAnalysis`, `ProfileSummaryAnalysis`, and dominator info; updates the module profile summary using `InstrProfSummaryBuilder`; strips `InstrProfCntrInstBase` instrumentation on exit except pre-thinlink.
- Behavior details: post-thinlink only specialized modules are reprocessed; functions absent from flattened data are marked cold with zero entry count and cleared terminator `MD_prof`; indirect-call flattening uses `flattenVirtCalls()` and `annotateValueSite`.
- Risks/study notes: assumes unreachable blocks were already removed (`assert(areAllBBsReachable)`), so pass ordering matters. This file is the bridge from contextual profile form to ordinary PGO metadata, and also the cleanup point for contextual instrumentation intrinsics.
