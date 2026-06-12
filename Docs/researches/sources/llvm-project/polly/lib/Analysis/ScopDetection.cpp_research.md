# Research: sources/llvm-project/polly/lib/Analysis/ScopDetection.cpp

## Purpose

`ScopDetection.cpp` finds maximal regions of a function that can be represented as Polly static control parts. It validates LLVM regions against SCoP requirements: structured single-entry/single-exit control flow, affine branches and loop bounds, representable memory accesses, acceptable calls/intrinsics, compatible types, manageable aliasing, and expected profitability.

The file is the front gate for Polly. It records valid regions and rejection reasons, optionally expands canonical regions into larger valid regions, emits diagnostics and optimization remarks, and provides the new pass-manager `ScopAnalysis` result consumed by SCoP construction.

## Important APIs and Data Structures

- `ScopDetection::ScopDetection(...)` stores references to `DominatorTree`, `ScalarEvolution`, `LoopInfo`, `RegionInfo`, `AAResults`, and `OptimizationRemarkEmitter`.
- `ScopDetection::detect(Function &F)` is the top-level detection driver. It filters functions, validates the region tree, prunes unprofitable regions, updates statistics, emits missed remarks, and optionally prints locations.
- `ScopDetection::findScops(Region &R)` recursively checks regions, records valid ones, descends into subregions on failure, and attempts expansion with `expandRegion`.
- `ScopDetection::isValidRegion`, `allBlocksValid`, `isValidLoop`, `isValidCFG`, `isValidInstruction`, `isValidMemoryAccess`, `isValidAccess`, `isValidCallInst`, and `isValidIntrinsicInst` implement the validation rules.
- `ScopDetection::isValidBranch`, `isValidSwitch`, `isAffine`, `onlyValidRequiredInvariantLoads`, and `involvesMultiplePtrs` validate control and SCEV expressions.
- Delinearization helpers include `SCEVRemoveMax`, `getDelinearizationTerms`, `hasValidArraySizes`, `computeAccessFunctions`, `hasBaseAffineAccesses`, and `hasAffineMemoryAccesses`.
- Region/profitability helpers include `countBeneficialLoops`, `countBeneficialSubLoops`, `isProfitableRegion`, `hasSufficientCompute`, `hasPossiblyDistributableLoop`, `regionWithoutLoops`, and `isReducibleRegion`.
- Diagnostics and query APIs include `invalid<ReportTy>`, `regionIsInvalidBecause`, `lookupRejectionLog`, `getDetectionContext`, `emitMissedRemarks`, `printLocations`, `verifyRegion`, and `verifyAnalysis`.
- Pass-manager entry points are `ScopAnalysis::run` and `ScopAnalysisPrinterPass::run`.
- Central state includes `ValidRegions`, `DetectionContextMap`, `DetectionContext`, `RejectLog`, `RequiredILS`, `NonAffineSubRegionSet`, `BoxedLoopsSet`, `Accesses`, `NonAffineAccesses`, `InsnToMemAcc`, `ElementSize`, `AliasSetTracker`, and `ErrorBlockCache`.

## Control Flow

Detection starts in `detect`. It first applies coarse filters: skip unprofitable loop-free functions when configured, match `-polly-only-func`, reject `-polly-ignore-func`, and reject functions marked with `polly.skip.fn`. It then calls `findScops` on the top-level region.

`findScops` creates a `DetectionContext`, rejects loop-free regions when unprofitable regions are disabled, otherwise calls `isValidRegion`. If valid, the region is inserted into `ValidRegions`. If invalid, subregions are checked recursively. Afterward, valid subregions may be expanded into larger non-canonical regions with `expandRegion`, replacing smaller regions when the expanded candidate validates.

`isValidRegion` rejects forbidden top-level regions, unreachable exits, unmatched `-polly-only-region` entries, indirect/callbr predecessors, and function-entry-containing regions. It delegates most work to `allBlocksValid`, then checks reducibility with a DFS that treats non-natural backedges as irreducible control flow.

`allBlocksValid` first validates loops whose headers are in the region, rejecting partial loop latch coverage, no-exit loops, multiple-exit loops, or uncomputable trip counts unless non-affine subloops can be boxed. It then validates each block's terminator and non-terminator instructions, skipping instruction validation inside error blocks. Finally it verifies affine or allowed overapproximated memory accesses.

Control-flow validation accepts unconditional branches, top-level returns, allowed unreachable blocks, affine conditional branches, affine switches, and configured non-affine subregion overapproximations. Branch conditions may be constants, boolean and/or trees, selected PHI constants from non-error paths, hoistable invariant loads for non-loop branches, or affine integer comparisons.

Memory validation extracts SCEV access functions and base pointers, requires invariant base addresses, rejects undefined base pointers, `inttoptr`, incompatible element sizes when disallowed, non-simple memory operations, unknown instructions, and unsupported calls. It records alias sets unless aliasing is ignored, and allows runtime alias checks if base pointers can be made available.

After valid regions are collected, `detect` updates loop-depth statistics and removes regions failing `isProfitableRegion` unless `PollyProcessUnprofitable` is enabled. Missed remarks are emitted from rejection logs when failure tracking is active.

## Dependencies

This file depends on Polly headers for options, detection diagnostics, SCEV validation, SCoP helpers, and source locations. LLVM dependencies include alias analysis, delinearization, load safety, loop/region/scalar-evolution analyses, dominator trees, optimization remarks, IR instructions/intrinsics, regex matching, diagnostic reporting, and statistics.

Important options include `-polly-process-unprofitable`, `-polly-only-func`, `-polly-ignore-func`, `-polly-detect-full-functions`, `-polly-only-region`, `-polly-ignore-aliasing`, `-polly-allow-unsigned-operations`, `-polly-use-runtime-alias-checks`, `-polly-report`, `-polly-allow-differing-element-types`, `-polly-allow-nonaffine`, `-polly-allow-modref-calls`, `-polly-allow-nonaffine-branches`, `-polly-allow-nonaffine-loops`, `-polly-detect-track-failures`, `-polly-detect-keep-going`, `-polly-delinearize`, `-polly-detect-verify`, `-polly-invariant-load-hoisting`, and `-polly-allow-error-blocks`.

The detection result is tightly coupled to `ScopBuilder.cpp`: detection classifies required invariant loads, non-affine subregions, boxed loops, memory access shapes, and rejection logs that the builder later consumes.

## Integration Points

- New pass manager: `ScopAnalysis::run` gathers `LoopAnalysis`, `RegionInfoAnalysis`, `AAManager`, `ScalarEvolutionAnalysis`, `DominatorTreeAnalysis`, and `OptimizationRemarkEmitterAnalysis`, then returns a populated `ScopDetection`.
- Printer pass: `ScopAnalysisPrinterPass::run` prints valid region names for a function.
- Diagnostic integration: `emitMissedRemarks` calls the diagnostic helpers from `ScopDetectionDiagnostic.cpp`; `printLocations` emits `DiagnosticScopFound`.
- Graph visualization integration: `ScopGraphPrinter.cpp` queries `isMaxRegionInScop`, `regionIsInvalidBecause`, and iterates valid regions.
- Builder integration: `ScopBuilder` queries `getDetectionContext`, `isErrorBlock`, non-affine/boxed-loop sets, required invariant loads, and ID allocation through detection state.
- LLVM attribute integration: `markFunctionAsInvalid` adds `polly.skip.fn`; `isValidFunction` uses that attribute as a hard skip.

## Risks

- Validation short-circuiting and `KeepGoing` must preserve `Context.IsInvalid` and rejection logs consistently. Some failures still return `false` without a detailed `Report*`, so diagnostics can be incomplete.
- Non-affine overapproximation can keep regions valid while losing precision. This shifts burden to `ScopBuilder` and later code generation to remain conservative.
- Runtime alias checks rely on being able to materialize base pointers outside the SCoP or through hoistable invariant loads. Misclassification can lead to unsound versioning checks.
- Delinearization uses heuristics over SCEV terms, `smax(0, size)` rewrites, and element-size tracking. Bad shape recovery can reject valid cases or produce less precise accesses.
- Error-block detection speculates that certain rarely executed blocks can be ignored. The logic depends on dominance, region containment, calls, non-returning behavior, and configuration.
- Profitability pruning is policy-driven and can hide otherwise valid SCoPs, especially when `PollyProcessUnprofitable` is false and loop trip counts or instruction density are conservative.
- Reducibility checking is independent from LLVM loop analysis and must stay in sync with region semantics; irreducible CFGs are rejected late after other checks may have logged data.

## Test and Build Signals

- `ScopAnalysisPrinterPass` output should show `Detected Scops in Function ...` and `Valid Region for Scop: ...` for positive detection tests.
- Negative tests should inspect optimization remarks/rejection diagnostics for invalid terminators, non-affine branches, loop-bound failures, aliasing, unsupported calls, incompatible types, alloca, function entry regions, and unprofitable regions.
- Option-sensitive tests should cover function/region filters, full-function detection, unsigned comparisons, non-affine branches/loops, delinearization, runtime alias checks, invariant-load hoisting, and `-polly-detect-keep-going`.
- Build signals include successful compilation against current LLVM APIs for `MemoryEffects`, `AAManager`, new pass-manager analyses, `ScalarEvolution`, `RegionInfo`, and `OptimizationRemarkEmitter`.
- Debug-only `-polly-detect-verify` exercises revalidation of detected regions and should assert if a valid-region cache diverges from validation rules.
