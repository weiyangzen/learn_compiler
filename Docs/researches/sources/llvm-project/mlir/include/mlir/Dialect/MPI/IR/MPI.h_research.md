# Research: sources/llvm-project/mlir/include/mlir/Dialect/MPI/IR/MPI.h

## Purpose
This is the main public C++ include for the MPI dialect. It exposes the dialect, generated MPI types, enum attributes, attribute definitions, and operation classes.

## Important APIs/data structures
The header includes generated `MPIDialect.h.inc`, `MPITypesGen.h.inc`, `MPIEnums.h.inc`, `MPIAttrDefs.h.inc`, and `MPIOps.h.inc`. It uses `GET_TYPEDEF_CLASSES`, `GET_ATTRDEF_CLASSES`, and `GET_OP_CLASSES` to select generated declarations.

## Control flow
There is no runtime control flow. The include order makes the dialect visible first, then types, enums, attributes, and operation declarations.

## Dependencies
Dependencies include bytecode op interfaces, dialect and op definition/implementation support, and side-effect interfaces. Generated files come from the MPI IR CMake TableGen rules.

## Integration points
Dialect implementations, transformations, and lowering code include this file to reference `mpi` ops, `!mpi.comm`, `!mpi.retval`, `!mpi.request`, `#mpi.errclass`, and MPI reduction enums.

## Risks
Include ordering matters because operations refer to generated types and attributes. Mismatches between TableGen output names and included filenames will cause direct compile failures.

## Test/build signals
Compilation of MPI dialect implementation and clients is the main signal. Parser/printer tests for MPI types, attributes, and operations validate generated declarations against runtime behavior.
