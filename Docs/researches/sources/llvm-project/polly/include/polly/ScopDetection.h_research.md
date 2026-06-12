# Research: sources/llvm-project/polly/include/polly/ScopDetection.h

## Purpose

`ScopDetection.h` declares Polly's analysis for finding maximal static control parts in an LLVM function. It checks control flow, loop bounds, branch conditions, memory accesses, calls, profitability, and reducibility before marking regions as valid SCoPs.

## Important APIs and Data Structures

- `ScopDetection` stores `ValidRegions`, a `DetectionContextMap`, analysis references, and an error-block cache.
- `DetectionContext` tracks a candidate region, batched alias analysis, alias sets, rejection log, access functions, non-affine accesses, non-affine subregions, boxed loops, required invariant loads, and memory-access metadata.
- `ArrayShape`, `MemAcc`, `MapInsnToMemAcc`, `BaseToAFs`, and `BaseToElSize` support memory-access validation and delinearization.
- Public APIs include `detect`, `isMaxRegionInScop`, `getDetectionContext`, `lookupRejectionLog`, `regionIsInvalidBecause`, iterators over valid regions, `emitMissedRemarks`, `verifyAnalysis`, `verifyRegion`, `countBeneficialLoops`, and `isErrorBlock`.
- `ScopAnalysis` and `ScopAnalysisPrinterPass` adapt detection to LLVM's new pass manager.

## Control Flow

`detect(Function &F)` scans the region tree, checks candidate regions, possibly expands valid regions, records valid maximal regions, and stores rejection information. Candidate validation checks blocks, loops, CFG, instructions, memory accesses, calls, invariance, delinearization, and profitability. Consumers later query valid regions and detection contexts while `ScopBuilder` creates SCoP IR.

## Dependencies

The header includes `ScopDetectionDiagnostic.h`, `Support/ScopHelper.h`, LLVM alias analysis, alias-set tracking, region info, and ScalarEvolution expressions. It depends heavily on LLVM `DominatorTree`, `LoopInfo`, `RegionInfo`, `AAResults`, `ScalarEvolution`, and `OptimizationRemarkEmitter`.

## Integration Points

Detection is the entry gate for `ScopInfo` and `ScopBuilder`. Diagnostics are routed through `RejectLog` and optimization remarks. Phase-manager detection/printing/graphing phases consume this analysis, and code generation depends on detection preserving valid single-entry/single-exit structured regions.

## Risks

False positives cause wrong-code because invalid regions enter the polyhedral pipeline. False negatives reduce optimization coverage. Delinearization, invariant-load assumptions, runtime alias-check policy, unsigned operations, and profitability flags all change acceptance behavior. Cached detection contexts must be invalidated if transformations affect regions.

## Test and Build Signals

Tests should cover valid affine regions, invalid CFG, irreducible regions, non-affine branches, calls, memory access forms, delinearization, profitability filtering, OpenMP/function invalidation, and diagnostic remarks. Build signals include LLVM analysis API changes and changes to SCEV, alias, or region interfaces.
