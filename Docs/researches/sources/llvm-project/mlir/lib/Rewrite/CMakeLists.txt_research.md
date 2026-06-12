# Research: sources/llvm-project/mlir/lib/Rewrite/CMakeLists.txt

## Purpose
Defines the `MLIRRewrite` library and optional `MLIRRewritePDL` library for PDL-backed pattern matching.

## Important APIs/data structures
Always builds `FrozenRewritePatternSet.cpp` and `PatternApplicator.cpp`. Conditionally builds `ByteCode.cpp` into `MLIRRewritePDL` when `MLIR_ENABLE_PDL_IN_PATTERNMATCH` is true.

## Control Flow
CMake creates the core rewrite target with IR and side-effect interface links. In PDL-enabled builds, it creates the PDL bytecode target, links PDL/PDLInterp/PDLToPDLInterp libraries, and links those back into `MLIRRewrite`.

## Dependencies
Depends on generated generic headers and conversion pass includes, plus conditional PDL dialect/conversion libraries.

## Integration Points
Provides the central rewrite library used by greedy pattern drivers, reducers, transforms, and dialect canonicalization infrastructure.

## Risks
Feature-gated bytecode support means downstream behavior changes by build configuration. Link dependencies must avoid cycles while still exposing PDL support through `MLIRRewrite`.

## Test/build signals
Successful builds in PDL-enabled and PDL-disabled configurations are important. Runtime rewrite tests should confirm native patterns work in both configurations.
