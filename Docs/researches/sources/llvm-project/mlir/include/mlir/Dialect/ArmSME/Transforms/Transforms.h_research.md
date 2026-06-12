# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/Transforms/Transforms.h

## Purpose
This header declares ArmSME transformation helper entrypoints that are shared by passes and lowerings.

## Important APIs/Data Structures
The APIs are `mlir::arm_sme::populateOuterProductFusionPatterns(RewritePatternSet &patterns)` and `mlir::arm_sme::allocateSMETiles(FunctionOpInterface function, bool dumpRanges = false)`. It forward declares LLVM conversion-related classes and `RewritePatternSet`.

## Control Flow
Passes call `populateOuterProductFusionPatterns` to add rewrite patterns to a set, then apply them greedily or through a pass driver. Tile allocation calls `allocateSMETiles` on a function after lowering to control flow so it can assign concrete tile IDs based on live ranges.

## Dependencies
It includes `mlir/Interfaces/FunctionInterfaces.h` and forward declares conversion target/type converter classes. It relies semantically on ArmSME tile op interfaces and control-flow-lowered functions.

## Integration Points
The outer product fusion pass declared in `Passes.h` uses the pattern population API. The tile allocation testing pass and ArmSME-to-LLVM conversion can use `allocateSMETiles` before lowering tile operations to intrinsic IDs.

## Risks
Tile allocation requires CF dialect lowering as documented; running too early can yield incorrect liveness or allocation failure. Fusion patterns must match the operation families and packing layouts described in `ArmSMEOps.td`.

## Test/Build Signals
Tests should exercise pattern population through the outer product fusion pass and direct tile allocation through the test pass. Build coverage includes implementation files that include this header and link against ArmSME IR.
