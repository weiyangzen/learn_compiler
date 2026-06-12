# Research: sources/llvm-project/mlir/examples/transform/Ch3/lib/CMakeLists.txt

## Purpose
This CMake file builds the Chapter 3 transform tutorial extension library.

## Important APIs/Data Structures
It declares `MyExtensionCh3` with `add_mlir_example_library`, compiles `MyExtension.cpp`, exposes the chapter include directory through `ADDITIONAL_HEADER_DIRS`, depends on `MyExtensionCh3IncGen`, and links `MLIRTransformDialect, MLIRFuncDialect, and MLIRSCFDialect`.

## Control Flow
CMake waits for TableGen-generated declarations and definitions, then compiles the implementation file and links it against the MLIR libraries needed by the extension operations.

## Dependencies
Dependencies are the generated include target from the sibling include CMake file, the chapter `MyExtension.cpp`, and the listed MLIR libraries.

## Integration Points
The library integrates into `transform-opt-ch3` through the chapter executable link line. Its exported registration function is declared in the chapter header and defined in this library.

## Risks
Risks include missing link libraries when implementation starts using additional dialects or interfaces, and compile failures if generated ODS files are not produced before this library is built.

## Test/Build Signals
Build signals are successful creation of `MyExtensionCh3`, successful dependency on `MyExtensionCh3IncGen`, and clean linkage into the chapter tool.
