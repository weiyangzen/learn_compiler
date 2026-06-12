# Research: sources/llvm-project/mlir/lib/Dialect/Transform/DebugExtension/CMakeLists.txt

## Purpose
Defines the `MLIRTransformDebugExtension` library target for the Transform dialect debug extension.

## Important APIs/data structures
- Uses `add_mlir_dialect_library`.
- Source files are `DebugExtension.cpp` and `DebugExtensionOps.cpp`.
- Declares dependency `MLIRTransformDialectDebugExtensionOpsIncGen`.
- Links publicly to `MLIRIR` and `MLIRTransformDialect`.

## Control Flow
CMake creates a dialect library target, ensures generated operation declarations are available before compiling, and links the target with core IR and Transform dialect libraries.

## Dependencies
Depends on generated ODS output for debug extension ops and the core Transform dialect. The C++ files include generated `.cpp.inc` operation class definitions.

## Integration Points
The library provides extension registration and debug transform operations that can be linked into tools or tests using the Transform dialect.

## Risks
If the generated op include target is stale or missing, compilation of `DebugExtensionOps.cpp` fails. Public linkage means ABI or interface changes in `MLIRTransformDialect` can affect this library.

## Test/build signals
Build should generate `MLIRTransformDialectDebugExtensionOpsIncGen` before compiling this target. Link tests or tools should be able to register the debug extension and use its operations.
