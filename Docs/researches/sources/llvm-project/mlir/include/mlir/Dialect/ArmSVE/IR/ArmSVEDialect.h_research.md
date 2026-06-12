# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/IR/ArmSVEDialect.h

## Purpose
Provides the public C++ include point for the ArmSVE dialect and its generated operation classes.

## Important APIs/Data Structures
The header includes `ArmSVE.h.inc` for the dialect class and, under `GET_OP_CLASSES`, includes `ArmSVE.cpp.inc` for generated op declarations.

## Control Flow
C++ users include this header to make the dialect and operation classes visible. Dialect registration and op methods are generated from `ArmSVE.td` and compiled through the matching implementation file.

## Dependencies
It depends on MLIR builtin types, dialect declarations, operation support, side effect interfaces, and the TableGen products emitted by the ArmSVE IR CMake target.

## Integration Points
This is the normal include used by transformations, conversions, and tests that need to construct or match ArmSVE operations.

## Risks
Generated include ordering is important: dialect declarations must be available before generated op classes. Stale TableGen outputs or missing CMake dependencies will surface as missing class declarations.

## Test/Build Signals
Successful compilation of clients including `ArmSVEDialect.h` validates the header. Parser/printer tests for ArmSVE ops exercise the generated class declarations indirectly.
