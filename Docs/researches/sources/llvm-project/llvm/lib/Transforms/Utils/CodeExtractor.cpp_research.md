# Research: sources/llvm-project/llvm/lib/Transforms/Utils/CodeExtractor.cpp

Source group: `group-006688-74210b2df8a4`
Grouped report: `Docs/researches/groups/group-006688-74210b2df8a4_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/CodeExtractor.cpp`
- Purpose: implements region outlining from a set of basic blocks into a new internal function, replacing the original region with a call/switch-based control-flow stub and preserving SSA/debug/profile state as much as possible.
- Important symbols: `CodeExtractor`, `CodeExtractorAnalysisCache`, `buildExtractionBlockSet`, `isBlockValidForExtraction`, `findAllocas`, `findInputsOutputs`, `constructFunctionDeclaration`, `emitFunctionBody`, `emitReplacerCall`, `insertReplacerCall`, `fixupDebugInfoPostExtraction`. The hidden CLI knob `aggregate-extracted-args` forces live-ins/live-outs into a struct parameter.
- Key configuration/behavior: extraction legality rejects block addresses, `musttail`, `eh_typeid_for`, unsupported varargs/lifetime/alloca cases, and malformed EH subgraphs. Return shape is synthesized by `getSwitchType()` and `ExtractedFuncRetVals`: `void`/`i1`/`i16` depending on exit count, or direct return of one output when `FuncRetVal` is used.
- Dependencies: deeply tied to LLVM IR analyses and mutation utilities: `DominatorTree`, `BlockFrequencyInfo`, `BranchProbabilityInfo`, `AssumptionCache`, lifetime intrinsics, EH pads, `SplitBlock`, debug metadata cloning/remapping, and module `DataLayout`/target triple.
- Integration role: this is the core utility behind passes that outline loops/regions/hot-cold splits/parallel regions. It also preserves profile counts/edge weights and reconstructs caller-side loads/stores/lifetime markers so later optimizers still see valid IR.
- Risks: very high semantic surface area. Subtle failure modes include EH CFG legality, varargs handling, shrink-wrapped allocas/lifetime markers, address-space-cast alignment assumptions, PHI splitting at entry/exit, stale assumption cache, and debug metadata remapping when values move across functions.
- Study notes: trace `extractCodeRegion()` end-to-end; it is the orchestration path. The core mental model is: normalize CFG -> compute live-ins/live-outs and movable allocas -> build new callee signature/body -> emit caller stub -> patch PHIs/debug/profile metadata.
