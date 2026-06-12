# Research: sources/llvm-project/mlir/include/mlir/Dialect/MPI/IR/MPITypes.td

## Purpose
This TableGen file defines MPI dialect types representing handles and return values used by MPI operations.

## Important APIs/data structures
`MPI_Type` is the local typedef base class. Concrete types are `MPI_Retval` with mnemonic `retval`, `MPI_Comm` with mnemonic `comm`, `MPI_Request` with mnemonic `request`, and `MPI_Status` with mnemonic `status`.

## Control flow
TableGen includes type support and the MPI dialect record, defines the base type class, then declares handle-like types. Generated declarations and definitions are emitted by the MPI IR CMake file and included by `MPI.h`.

## Dependencies
Dependencies include `AttrTypeBase.td` and `MPI.td`. Type parsing and printing use the default dialect type parser/printer enabled in `MPI_Dialect`.

## Integration points
`MPIOps.td` uses `MPI_Comm` for communicators, `MPI_Retval` for optional error results and checks, and `MPI_Request` for non-blocking communication plus wait. `MPI_Status` is defined for future status modeling, while current receive/wait descriptions mention status is ignored.

## Risks
These types model opaque MPI handles; they do not encode communicator membership, request completion state, or status payloads. Analyses and verifiers must rely on operation semantics rather than type parameters.

## Test/build signals
TableGen typedef generation and compilation through `MPI.h` validate this file. Parser/printer tests for `!mpi.retval`, `!mpi.comm`, `!mpi.request`, and `!mpi.status` validate textual behavior.
