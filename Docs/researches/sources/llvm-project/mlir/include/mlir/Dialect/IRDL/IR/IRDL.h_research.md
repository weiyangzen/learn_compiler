# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IR/IRDL.h

## Purpose
Declares the public C++ include surface for the IR Definition Language dialect by including generated dialect, type, enum, attribute, and operation classes.

## Important APIs/data structures
The header forward declares `irdl::OpDef` and `irdl::OpDefAttr`, then includes `IRDLDialect.h.inc`, `IRDLTypesGen.h.inc`, `IRDLEnums.h.inc`, `IRDLAttributes.h.inc`, and `IRDLOps.h.inc`.

## Control flow
Consumers include this header to obtain the generated IRDL dialect and op/type/attr APIs. The header orders includes so interfaces and traits are available before generated op declarations.

## Dependencies
Includes bytecode op interface, `IRDLInterfaces.h`, `IRDLTraits.h`, symbol table, infer type interface, side-effect interfaces, and generated files from the IRDL CMake/TableGen pipeline.

## Integration points
Used by IRDL parser/verifier/loading code and by clients that construct or analyze IRDL dialect definitions. It ties together generated artifacts from `IRDL.td`, `IRDLOps.td`, `IRDLTypes.td`, `IRDLAttributes.td`, and interface definitions.

## Risks
Include order matters because generated ops may reference interfaces, traits, attrs, and enums. Missing generated files usually indicates CMake dependency issues rather than a problem in this header.

## Test/build signals
C++ compilation is the primary signal. Parser/printer and verifier tests for IRDL ops/types/attributes indirectly validate this umbrella header.
