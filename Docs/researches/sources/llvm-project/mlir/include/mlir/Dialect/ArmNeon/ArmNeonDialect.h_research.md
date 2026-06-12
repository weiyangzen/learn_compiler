# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmNeon/ArmNeonDialect.h

## Purpose
This header is the public C++ include for the ArmNeon dialect operation classes. It pulls in the dialect declaration and generated operation class declarations.

## Important APIs/Data Structures
The header includes `mlir/Dialect/ArmNeon/ArmNeonDialect.h.inc` for the generated dialect class and `mlir/Dialect/ArmNeon/ArmNeon.h.inc` under `GET_OP_CLASSES` for generated op classes.

## Control Flow
Clients include this header to access the generated ArmNeon dialect and operations. The generated declarations are produced from `ArmNeon.td` during the CMake/TableGen phase.

## Dependencies
It includes MLIR `Dialect`, `OpDefinition`, and `OpImplementation` headers. The generated includes depend on the TableGen rules in `ArmNeon/CMakeLists.txt`.

## Integration Points
This is the C++ entry point for passes, parsers, canonicalizers, and conversions that create or match `arm_neon` operations. It also supports transform patterns that lower vector contractions into ArmNeon ops.

## Risks
The header is sensitive to generated include names. If CMake generation and include paths drift, downstream users fail to compile. Any additional hand-written APIs would need to preserve the current lightweight include role.

## Test/Build Signals
The main signal is successful compilation of translation units that include this header after TableGen generation. Operation parser/lowering tests indirectly validate that generated op classes are visible and registered.
