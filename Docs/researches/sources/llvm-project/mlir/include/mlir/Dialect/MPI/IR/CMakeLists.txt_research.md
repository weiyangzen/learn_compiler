# Research: sources/llvm-project/mlir/include/mlir/Dialect/MPI/IR/CMakeLists.txt

## Purpose
This file configures generation for the MPI dialect, operation declarations/definitions, type declarations/definitions, enum declarations/definitions, attribute definitions, and dialect documentation.

## Important APIs/data structures
It uses `add_mlir_dialect(MPI mpi)`, `add_mlir_doc`, `mlir_tablegen`, and `add_mlir_dialect_tablegen_target`. Generated artifacts include `MPIOps.h.inc`, `MPIOps.cpp.inc`, `MPITypesGen.h.inc`, `MPITypesGen.cpp.inc`, `MPIEnums.h.inc`, `MPIEnums.cpp.inc`, `MPIAttrDefs.h.inc`, and `MPIAttrDefs.cpp.inc`.

## Control flow
CMake first registers the dialect and docs, then sets `LLVM_TARGET_DEFINITIONS` to `MPIOps.td` for ops, to `MPITypes.td` for types, and to `MPI.td` for enums and attributes.

## Dependencies
The file depends on `MPI.td`, `MPIOps.td`, and `MPITypes.td`, plus MLIR's TableGen CMake macros.

## Integration points
Generated includes are consumed by `MPI.h`. Documentation output integrates MPI operation docs with MLIR dialect documentation.

## Risks
The generated type include uses the `MPITypesGen` name rather than the raw TableGen filename, so include names must remain synchronized with `MPI.h`. Enum and attr generation share `MPI.td`, so changes there affect multiple generated outputs.

## Test/build signals
CMake generation, TableGen output creation, and compilation of `MPI.h` users validate the build wiring. Generated dialect docs are an additional signal.
