# Research: sources/llvm-project/mlir/lib/Dialect/Async/Transforms/PassDetail.cpp

## Purpose
Implements shared async transform utilities, currently focused on cloning constant-like operations into a region to reduce captures before outlining async bodies.

## Important APIs/data structures
Defines two overloads of `mlir::async::cloneConstantsIntoTheRegion`: one that constructs an `OpBuilder` for the region and one that accepts a caller-provided builder. It uses `llvm::SetVector<Value>` to collect captures and MLIR region utility APIs to inspect and rewrite uses.

## Control Flow
The implementation calls `getUsedValuesDefinedAbove` to find values captured from outside the target region. It sets insertion to the start of the region's first block. For each captured value, if the defining operation exists and has `OpTrait::ConstantLike`, it clones the operation into the region and replaces uses of each original result within the region with the cloned result.

## Dependencies
Depends on `PassDetail.h`, `mlir/IR/Builders.h`, and `mlir/Transforms/RegionUtils.h`. It is consumed by async outlining code in `AsyncToAsyncRuntime.cpp` and likely by other async transforms that outline regions.

## Integration Points
This helper is part of the `MLIRAsyncTransforms` library. It is used before creating outlined functions so compile-time constants do not become unnecessary function arguments.

## Risks
The helper assumes the target region is non-empty because it inserts at `region.front()`. It only clones operations with `ConstantLike`; other cheap captured values are still passed as function arguments. Replacement is region-scoped, which is correct for outlining but must not be changed to global replacement.

## Test/build signals
Build signal is compilation through `MLIRAsyncTransforms`. Behavioral tests should check outlined async functions with constants defined above the region and verify constants are cloned into the outlined body instead of passed as arguments.
