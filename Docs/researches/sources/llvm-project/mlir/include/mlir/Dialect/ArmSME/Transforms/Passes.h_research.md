# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/Transforms/Passes.h

## Purpose
This header is the public C++ entry point for ArmSME transform pass declarations and registration.

## Important APIs/Data Structures
It includes generated `PassesEnums.h.inc` and generated pass declarations via `GEN_PASS_DECL`. Explicit factory APIs include `createEnableArmStreamingPass`, `createOuterProductFusionPass`, and `createVectorLegalizationPass`. Generated registration is included under `GEN_PASS_REGISTRATION`.

## Control Flow
Clients include this header to create passes directly or register all ArmSME passes. `createEnableArmStreamingPass` accepts `ArmStreamingMode`, `ArmZaMode`, and booleans controlling conditional application based on ops or scalable vectors.

## Dependencies
It includes LLVM common type conversion support and MLIR pass support, and forward declares `RewritePatternSet`. Generated pass declarations come from `Transforms/Passes.td`.

## Integration Points
Used by tools and pipelines that enable streaming SVE mode, fuse ArmSME outer products, or legalize vectors for ArmSME lowering. It coordinates with operation definitions in `IR/ArmSMEOps.td` and utilities in `Transforms.h`.

## Risks
Factory defaults are behaviorally important: streaming defaults to enabled ABI-level streaming while ZA defaults disabled. Conditional flags can cause passes to skip annotation if detection logic does not match user expectations.

## Test/Build Signals
Compile coverage requires generated pass enum and declaration includes. Tests should instantiate each factory, run pass registration, and verify command-line pass options map to the correct generated enum values.
