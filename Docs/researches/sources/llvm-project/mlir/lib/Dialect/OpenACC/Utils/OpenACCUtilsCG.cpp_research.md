# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Utils/OpenACCUtilsCG.cpp

## Purpose
Implements code-generation helpers for data-layout lookup and construction of `acc.compute_region` operations from existing regions.

## Important APIs/data structures
Important functions are `getDataLayout` and `buildComputeRegion`. The implementation uses `DataLayout`, `DataLayoutOpInterface`, `ModuleOp`, `ComputeRegionOp`, `IRMapping`, `YieldOp`, and `wrapMultiBlockRegionWithSCFExecuteRegion`.

## Control Flow
`getDataLayout` walks up parent operations looking for an explicit data layout on a module or data-layout op, optionally returning a default module layout. `buildComputeRegion` creates a compute region with result types from requested outputs, creates entry block arguments for launch and input values, maps original inputs to new block args, clones a single-block region until its terminator or wraps a multi-block region in `scf.execute_region`, and emits an `acc.yield` with mapped outputs or execute-region results.

## Dependencies
Depends on OpenACC dialect and loop utilities, builtin ops, IR mapping, and LLVM STL helpers.

## Integration Points
Used by routine lowering and compute outlining-style code to package host regions into OpenACC compute regions with explicit launch/input/result contracts.

## Risks
The function asserts non-empty source regions and matching `inputArgsToMap` sizes. Multi-block output validation is assert-based. Failed multi-block wrapping erases the compute region and returns null.

## Test/build signals
Tests should cover explicit and default data layout lookup, single-block cloning, input-argument remapping, output yields, multi-block execute-region wrapping, and failure cleanup.
