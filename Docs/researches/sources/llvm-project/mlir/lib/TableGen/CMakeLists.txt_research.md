# Research: sources/llvm-project/mlir/lib/TableGen/CMakeLists.txt

## Purpose
Defines the static `MLIRTableGen` support library used by `mlir-tblgen` and related generator/unit-test code.

## Important APIs/data structures
Builds numerous TableGen wrapper/source files including argument, attribute/type, builders, constraints, dialects, formats, operators, passes, patterns, properties, regions, successors, traits, and types.

## Control Flow
CMake creates a static library with `DISABLE_LLVM_LINK_LLVM_DYLIB`, configures header directories, places the target in `MLIR/Tablegenning`, validates link libraries, and installs the library.

## Dependencies
The comments explicitly constrain dependencies: this library must avoid dependencies that may be transitively included in `libMLIR.so` or `libLLVM.so`, and cannot use non-header-only `MLIRSupport`.

## Integration Points
Linked into `mlir-tblgen` and tests that need TableGen wrappers while preserving special static-link behavior.

## Risks
Adding ordinary MLIR/LLVM dylib dependencies can break builds with `LLVM_BUILD_LLVM_DYLIB` and `LLVM_LINK_LLVM_DYLIB`.

## Test/build signals
Builds with dylib configurations are the key signal, along with `mlir-tblgen` functionality and TableGen unit tests.
