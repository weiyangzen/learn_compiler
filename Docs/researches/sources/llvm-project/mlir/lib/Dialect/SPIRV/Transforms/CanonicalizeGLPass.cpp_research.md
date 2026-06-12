# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Transforms/CanonicalizeGLPass.cpp

## Purpose
This file implements the SPIR-V GLSL-related canonicalization pass.

## Important APIs/data structures
`CanonicalizeGLPass` derives from the generated `SPIRVCanonicalizeGLPassBase`. It uses `RewritePatternSet`, `spirv::populateSPIRVGLCanonicalizationPatterns`, and `applyPatternsGreedily`.

## Control flow
`runOnOperation` creates a pattern set, populates it with SPIR-V GL canonicalization patterns, applies them greedily to the current operation, and signals pass failure if the greedy rewrite driver fails.

## Dependencies
The pass depends on generated pass declarations, `SPIRVGLCanonicalization.h`, and MLIR's greedy pattern rewrite driver.

## Integration points
This pass is built into `MLIRSPIRVTransforms` and participates in SPIR-V transform pipelines that need GL-specific canonical forms before translation or further legalization.

## Risks
All rewrite semantics are delegated to `populateSPIRVGLCanonicalizationPatterns`, so pass behavior changes when that pattern population changes. Greedy application can expose non-converging pattern bugs in the populated set.

## Test/build signals
Build requires generated pass definitions from `Passes.h.inc`. Tests should invoke the pass on SPIR-V ops affected by GL canonicalization and check fixed-point output plus failure behavior for invalid rewrite cycles.
