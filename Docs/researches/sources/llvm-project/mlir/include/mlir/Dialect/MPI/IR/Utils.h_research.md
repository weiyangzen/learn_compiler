# Research: sources/llvm-project/mlir/include/mlir/Dialect/MPI/IR/Utils.h

## Purpose
This header provides a templated canonicalization helper for folding MPI communicator queries to constants supplied by DLTI attributes.

## Important APIs/data structures
The central API is `template <typename OpT> LogicalResult FoldToDLTIConst(OpT op, const char *key, PatternRewriter &b)`. It expects an operation with `getComm()`, `getRetval()`, location access, and replaceable results.

## Control flow
The helper checks that the queried communicator is defined by `mpi::CommWorldOp`, queries DLTI with the provided key, requires an integer attribute, creates an `arith.constant` i32, and replaces the original op. If the op has an optional retval result, replacement preserves that existing retval value and replaces the query result with the constant; otherwise it replaces the op with the constant alone.

## Dependencies
It includes Arith, DLTI, MPI IR, and pattern matching. It depends on `dlti::query`, `IntegerAttr`, `arith::ConstantOp`, and MLIR rewrite replacement APIs.

## Integration points
This utility is intended for canonicalizers of operations such as `mpi.comm_rank` and `mpi.comm_size`, where world rank or size can be known from DLTI metadata. It integrates MPI IR with target/data-layout metadata.

## Risks
The template assumes a specific result layout and accessors; using it with an incompatible op will fail to compile or replace results incorrectly. It emits an op error if the DLTI attribute is non-integer, so malformed metadata becomes an IR diagnostic.

## Test/build signals
Canonicalizer tests should cover successful folding with integer DLTI attributes, no folding for non-`comm_world` communicators, missing DLTI keys, non-integer attribute diagnostics, and both optional-retval and no-retval result forms.
