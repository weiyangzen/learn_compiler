# Research: sources/llvm-project/mlir/include/mlir/Dialect/MPI/IR/MPI.td

## Purpose
This TableGen file defines the MPI dialect record and its enum-backed attributes. It models the dialect as an interface to MPI 4.0-style operations and defines MPI error classes and reduction operations.

## Important APIs/data structures
`MPI_Dialect` sets name `mpi`, namespace `::mlir::mpi`, and default attribute/type parsers. `MPI_ErrorClassEnum` enumerates MPI error classes from `MPI_SUCCESS` through `MPI_ERR_LASTCODE`, and `MPI_ErrorClassAttr` wraps it with mnemonic `errclass`. `MPI_ReductionOpEnum` enumerates predefined reduction operations such as `MPI_MAX`, `MPI_MIN`, `MPI_SUM`, `MPI_PROD`, logical/bitwise reductions, min/max loc, and replace.

## Control flow
TableGen declares enum cases, aggregates them into enum attributes, and configures generated C++ namespaces. Generated enum and attr files are produced from this source and included by `MPI.h`.

## Dependencies
The file includes `AttrTypeBase.td`, `OpBase.td`, and `EnumAttr.td`. It is included by MPI op and type definitions.

## Integration points
`MPI_ErrorClassAttr` is consumed by `mpi.retval_check`. `MPI_ReductionOpEnum` is consumed by collective reduction ops such as `mpi.allreduce` and `mpi.reduce_scatter_block`. The dialect record is shared by MPI operations and types.

## Risks
The enum integer values mirror MPI constants conceptually, but backend ABIs may vary. Lowering code must map these symbolic values carefully rather than assuming every implementation uses identical integer constants. The dialect description also warns that stability is not guaranteed.

## Test/build signals
TableGen enum/attr generation validates this file. Parser/printer tests for `#mpi.errclass<...>` and reduction op assembly validate textual integration. Lowering tests should check enum mapping to target MPI ABI calls.
