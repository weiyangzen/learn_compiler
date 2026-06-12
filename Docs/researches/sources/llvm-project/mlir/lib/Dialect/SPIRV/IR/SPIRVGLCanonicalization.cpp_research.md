# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVGLCanonicalization.cpp

## Purpose
This file exposes a population function for GLSL-specific SPIR-V canonicalization patterns. Its current role is to register generated comparison/select-to-clamp rewrites.

## Important APIs/data structures
The only exported function in this file is `mlir::spirv::populateSPIRVGLCanonicalizationPatterns(RewritePatternSet &results)`. It registers generated pattern classes named `ConvertComparisonIntoClamp1_*` and `ConvertComparisonIntoClamp2_*` for float, signed integer, and unsigned integer comparison ops.

## Control Flow
The file includes `SPIRVCanonicalization.inc` in an anonymous namespace, then `populateSPIRVGLCanonicalizationPatterns` adds all clamp conversion pattern classes to the provided rewrite set using the set's context.

## Dependencies
It depends on `SPIRVGLCanonicalization.h`, `SPIRVOps.h`, and generated `SPIRVCanonicalization.inc` from `SPIRVCanonicalization.td`.

## Integration Points
Passes or utilities that want GLSL extended-instruction canonicalization call `populateSPIRVGLCanonicalizationPatterns`. The patterns produce `spirv.GL.FClamp`, `spirv.GL.SClamp`, or `spirv.GL.UClamp` forms, so downstream SPIR-V legalization and lowering must support those ops.

## Risks
This file is a thin registration layer, so most semantic risk is in the TableGen patterns it registers. Missing a generated class name here means a valid pattern exists but is never applied.

## Test/build signals
Build fails if generated pattern names diverge from the TableGen definitions. Canonicalization tests should verify that calling the GL population hook rewrites both supported select/comparison clamp shapes.
