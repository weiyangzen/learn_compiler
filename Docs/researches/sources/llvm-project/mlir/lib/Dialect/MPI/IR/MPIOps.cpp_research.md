# Research: sources/llvm-project/mlir/lib/Dialect/MPI/IR/MPIOps.cpp

## Purpose
This file implements custom MPI operation verification and canonicalization patterns, then includes generated op method definitions.

## Important APIs/data structures
`ReduceScatterBlockOp::verify` checks send and receive buffer element type equality. `FoldCast<OpT>` canonicalizes selected communication ops by replacing a dynamic-shaped memref cast operand with its static-shaped source. `FoldRank` and `FoldSize` fold `mpi.comm_rank` and `mpi.comm_size` to DLTI constants using `FoldToDLTIConst`.

## Control Flow
Canonicalization pattern registration is per op: `SendOp`, `RecvOp`, `ISendOp`, and `IRecvOp` add `FoldCast`; `CommRankOp` adds `FoldRank`; `CommSizeOp` adds `FoldSize`. The cast fold checks that the operation reference is dynamically shaped, defined by `memref.cast`, and the cast source is statically shaped, then updates the operand in place.

## Dependencies
The file depends on MPI IR, MPI IR utilities, MemRef IR, MLIR builders, and builtin attributes. DLTI folding is provided by `mlir/Dialect/MPI/IR/Utils.h`.

## Integration Points
These canonicalizers integrate with MLIR canonicalization pipelines and cleanup communication buffers after memref casts. The DLTI folds allow target/environment metadata to replace rank/size queries with constants.

## Risks
`FoldCast` assumes the op type exposes `getRef` and `getRefMutable`, so it only applies to compatible communication ops. It intentionally folds only dynamic-to-static cast cases and will not simplify all memref casts. Rank/size folding depends on exact DLTI keys, `MPI:comm_world_rank` and `MPI:comm_world_size`.

## Test/build signals
Canonicalization tests should cover send/recv/isend/irecv with dynamic memref casts from static sources, no-fold cases, DLTI rank/size constants, and `reduce_scatter_block` element type mismatches. Build success depends on generated `MPIOps.cpp.inc`.
