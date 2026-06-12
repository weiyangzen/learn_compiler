# Research: sources/llvm-project/mlir/include/mlir/Dialect/MPI/IR/MPIOps.td

## Purpose
This TableGen file defines operations for the MPI dialect, mapping core MPI runtime calls and collective communication primitives into MLIR operations with SSA values and memref operands.

## Important APIs/data structures
The local base is `MPI_Op`. Defined operations include `init`, `comm_world`, `comm_rank`, `comm_size`, `comm_split`, blocking and non-blocking send/receive, `allgather`, `allreduce`, `reduce_scatter_block`, `barrier`, `wait`, `finalize`, `retval_check`, and `error_class`. Types used include `MPI_Comm`, `MPI_Retval`, and `MPI_Request`; reductions use `MPI_ReductionOpEnum`.

## Control flow
The operation set models MPI lifetime and communication flow: initialize, obtain communicators, query rank/size, split communicators, perform point-to-point or collective operations, wait on non-blocking requests, check return values, and finalize. Optional `!mpi.retval` results allow error checking without forcing all ops to return status.

## Dependencies
The file includes MPI dialect definitions, MPI types, and side-effect interfaces. Many operations use `AnyMemRef` or `AnyNon0RankedMemRef`, so they depend on MLIR memref typing conventions.

## Integration points
The ops integrate with lowerings to concrete MPI libraries. Memory effects expose communication and runtime state to MLIR analyses. Canonicalizers are requested for communicator queries and point-to-point ops, and `ReduceScatterBlockOp` requests a verifier.

## Risks
The dialect abstracts MPI ABI details, so lowering must infer counts and datatypes from memref types correctly. Optional retval handling complicates replacement and canonicalization. Some collective ops lack explicit memory-effect traits in this file despite memref reads/writes in arguments, so analyses should be checked against generated behavior and interfaces.

## Test/build signals
TableGen op generation and C++ compilation validate syntax. Parser/printer tests should cover optional retval forms. Verifier tests should cover `reduce_scatter_block` shape constraints. Lowering tests should cover send/recv, non-blocking request/wait, collectives, and error-class checks.
