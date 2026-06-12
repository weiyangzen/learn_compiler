# Research: sources/llvm-project/mlir/lib/Dialect/Affine/Transforms/AffineScalarReplacement.cpp

## Purpose
This file implements the affine scalar replacement pass. The pass forwards affine memref stores to dominated loads where legal and removes redundant affine loads, which can eliminate temporary memrefs or reduce memory traffic.

## Important APIs/data structures
The pass class is `AffineScalarReplacement`, derived from `AffineScalarReplacementBase`. Its implementation is intentionally thin: `runOnOperation` calls `affineScalarReplace` with `DominanceInfo`, `PostDominanceInfo`, and `AliasAnalysis`.

## Control Flow
`createAffineScalarReplacementPass` constructs the pass. During execution, `runOnOperation` retrieves the current function and required analyses, then delegates the full transformation to the affine utility. There is no local pattern population or failure handling in this file.

## Dependencies
The file depends on MLIR alias analysis, dominance and post-dominance analyses, affine utility implementation, func ops, and generated pass declarations from `Passes.h.inc`.

## Integration Points
This pass is a `func::FuncOp` pipeline component. It is most useful after affine canonicalization and before lowering, when affine load/store structure is still visible and dominance/alias information can prove forwarding safe.

## Risks
Correctness is delegated to `affineScalarReplace`; if alias analysis is imprecise, opportunities may be missed, while incorrect alias reasoning would be a semantic risk. Since the wrapper does not report whether anything changed, pass pipelines must rely on IR diffs or downstream canonicalization for observation.

## Test/build signals
Tests should cover store-to-load forwarding, redundant load elimination, alias-blocked cases, dominance and post-dominance constraints, and unchanged behavior for unsafe memory patterns. Build success requires alias, dominance, func, and affine utility dependencies.
