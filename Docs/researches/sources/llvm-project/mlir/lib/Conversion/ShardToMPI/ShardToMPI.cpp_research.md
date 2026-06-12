# Research: sources/llvm-project/mlir/lib/Conversion/ShardToMPI/ShardToMPI.cpp

## Purpose
This file implements `ConvertShardToMPIPass`, translating Shard dialect sharding metadata, process-index queries, collectives, and halo exchange operations to MPI dialect operations plus tensor, memref, linalg, SCF, arith, affine, and control-flow support.

## Important APIs/data structures
Helpers include `getMixedAsValues`, `multiToLinearIndex`, `getMPIReductionOp`, and `CommOpPattern`. Conversion patterns include `ConvertGetShardingOp`, `ConvertShardingOp`, `ConvertProcessLinearIndexOp`, `ConvertNeighborsLinearIndicesOp`, `ConvertShardShapeOp`, `ConvertAllReduceOp`, `ConvertReduceScatterOp`, `ConvertAllGatherOp`, and `ConvertUpdateHaloOp`. A `TypeConverter` maps `shard::ShardingType` to a tuple-like set of ranked tensors.

## Control Flow
The pass builds conversion legality, registers type materialization for extracting converted sharding components from `UnrealizedConversionCastOp`, lowers shard ops through partial conversion, then runs a separate greedy folding pass. Collectives allocate or materialize contiguous buffers, derive communicators with `MPI_Comm_split`, call MPI collective ops, and convert back to tensor results when needed. Halo exchange walks split dimensions from high to low, builds subviews, and emits guarded send/recv sequences.

## Dependencies
The file depends on Shard ops/transforms, MPI, Func, Bufferization, Tensor, MemRef, Linalg, SCF, Arith, Affine, ControlFlow, SymbolTable, dialect conversion, and greedy rewrite infrastructure.

## Integration Points
It integrates with Shard transform helpers such as grid lookup, process index lowering, all-slice lowering, and folding patterns. Its output feeds later MPI lowering or runtime code generation.

## Risks
Several operations require static grid shapes, static contiguous row-major memrefs, or single-axis sharding in specific paths. Halo exchange uses serialized send/recv logic and temporary buffers. The viewed source contains duplicated lines for `curr`, `SymbolTableCollection`, and possibly other declarations, which are direct build risks in this checkout.

## Test/build signals
Tests should cover static and rejected dynamic grids, tensor and memref inputs, communicator splitting, allreduce, reduce-scatter with nonzero scatter dim, allgather with nonzero gather axis, neighbor boundaries, shard shape with explicit offsets, and halo updates. Compilation is an important signal due to the duplicated declarations noted above.
