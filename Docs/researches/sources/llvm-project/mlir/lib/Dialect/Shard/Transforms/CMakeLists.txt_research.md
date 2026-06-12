# Research: sources/llvm-project/mlir/lib/Dialect/Shard/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the Shard transforms library `MLIRShardTransforms`, which contains simplification, sharding propagation, partitioning, and lowering utilities for Shard dialect IR.

## Important APIs/data structures
It uses `add_mlir_dialect_library` with `Simplify.cpp`, `ShardingPropagation.cpp`, `Partition.cpp`, and `Transforms.cpp`. The target depends on `MLIRShardPassIncGen` and `MLIRShardingInterface`.

## Control Flow
CMake creates the target, registers the Shard include root, declares pass/interface generation dependencies, and links all dialects and utilities required by the transform implementations.

## Dependencies
The target links Affine, AffineUtils, Arith, ArithUtils, ControlFlow, ControlFlowInterfaces, Func, FunctionInterfaces, IR, Shard dialect, Pass, Support, Tensor, TOSA sharding interface implementation, and TransformUtils.

## Integration Points
This library is the build container for Shard passes and pattern population helpers. Tools that expose Shard propagation, simplification, partitioning, or op lowering need this target.

## Risks
The transform sources depend on a broad set of dialects. Adding lowerings or partition patterns that create new dialect ops requires updating `LINK_LIBS` and dependent dialect registration. Missing `MLIRShardPassIncGen` would break generated pass base includes.

## Test/build signals
Successful compilation confirms pass declarations and all linked dialect dependencies. Runtime tests should load Shard transform passes in `mlir-opt`, run them on representative annotated IR, and verify dependent dialect registration for ops introduced by rewrites.
