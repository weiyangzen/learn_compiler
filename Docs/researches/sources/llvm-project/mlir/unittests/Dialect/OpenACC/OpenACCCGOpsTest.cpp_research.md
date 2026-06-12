# Research: sources/llvm-project/mlir/unittests/Dialect/OpenACC/OpenACCCGOpsTest.cpp

## Purpose
This file tests OpenACC codegen operation behavior, specifically `ComputeRegionOp::wireHoistedValueThroughIns`.

## Important APIs/Data Structures
Key items are `buildComputeRegion`, `ComputeRegionOp`, `wireHoistedValueThroughIns`, `IRMapping`, `IRRewriter`, `HostContext`, `Region`, `BlockArgument`, `SerialOp`, `ParallelOp`, and GPU launch argument ops such as `ParWidthOp`.

## Control Flow
The fixture loads OpenACC, Arith, Func, and GPU dialects. Helpers build host modules/functions and source regions. `WireHoistedValueThroughInsAfterHoisting` creates a compute region with an internal constant used by `addi`, moves the constant before the compute region, then expects its uses inside the region to be rewired through `ins` block arguments. Negative tests ensure no rewiring occurs for unused external values or values already defined as region launch arguments.

## Dependencies
The file depends on OpenACC IR and codegen utilities, Arith/Func/GPU dialects, IR mapping, rewriting, and GoogleTest.

## Integration Points
It protects OpenACC codegen workflows that hoist values out of compute regions while preserving region-internal uses through input operands.

## Risks
Use replacement across region boundaries can create invalid dominance or leave stale operands. Launch arguments must not be treated as hoisted inputs.

## Test/Build Signals
Passing tests include `module->verify()` checks, signaling that rewired compute regions remain valid MLIR.
