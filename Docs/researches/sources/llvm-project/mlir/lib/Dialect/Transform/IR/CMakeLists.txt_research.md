# Research: sources/llvm-project/mlir/lib/Dialect/Transform/IR/CMakeLists.txt

## Purpose
Defines the core `MLIRTransformDialect` library target. It compiles attribute, dialect, operation, type, and utility implementations for the Transform dialect.

## Important APIs/data structures
- Uses `add_mlir_dialect_library(MLIRTransformDialect ...)`.
- Source files include `TransformAttrs.cpp`, `TransformDialect.cpp`, `TransformOps.cpp`, `TransformTypes.cpp`, and `Utils.cpp`.
- Public link libraries include IR, parser, pass, rewrite, transform interfaces, utilities, and several MLIR interfaces/dialects.

## Control Flow
CMake configures one library target from the listed sources and links it against all public dependencies needed by consumers of the Transform dialect IR.

## Dependencies
Depends on generated includes used by the listed C++ sources and on public MLIR components such as cast interfaces, function interfaces, LLVM dialect, side-effect interfaces, and transform dialect interfaces.

## Integration Points
This library is the core dependency for Transform dialect extensions and tools. The debug extension CMake file in this subset links against this target.

## Risks
Because many dependencies are public, changes to this target's link list affect downstream build consumers. Missing generated-source dependencies may not be obvious from this CMake file alone if they are declared elsewhere.

## Test/build signals
Successful build should produce `MLIRTransformDialect` and allow dependent extension libraries to link. Configure/build tests should ensure all listed public dependencies are available.
