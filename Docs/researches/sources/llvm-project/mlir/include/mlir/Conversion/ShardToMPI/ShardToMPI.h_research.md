# Research: sources/llvm-project/mlir/include/mlir/Conversion/ShardToMPI/ShardToMPI.h

## Purpose

This header exposes the generated pass declaration for converting the Shard dialect to the MPI dialect.

## Important APIs and Data Structures

The file selects `GEN_PASS_DECL_CONVERTSHARDTOMPIPASS` from `Passes.h.inc`. It references `Pass` and includes MLIR pass/support headers.

## Control Flow

Clients include the header to register or construct the generated `convert-shard-to-mpi` pass. The pass record in `Passes.td` declares the conversion and its command-line identity.

## Dependencies

Direct dependencies are `mlir/Pass/Pass.h`, `mlir/Support/LLVM.h`, and generated pass declarations. Semantic dependencies include Shard input operations, MPI output operations, and pass infrastructure.

## Integration Points

The pass connects distributed/tensor sharding IR to MPI communication IR, making it part of lowering pipelines for distributed execution.

## Risks

Shard-to-MPI lowering must preserve communication topology, data layout, and synchronization semantics. As a generated declaration header, it is sensitive to macro-name drift from `Passes.td`.

## Test and Build Signals

Build signals include generated declaration availability. Test signals include `convert-shard-to-mpi` registration and conversion tests where shard operations become MPI dialect operations without illegal source operations remaining.
