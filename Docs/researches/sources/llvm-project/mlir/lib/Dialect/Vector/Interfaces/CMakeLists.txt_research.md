# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Interfaces/CMakeLists.txt

## Purpose
This CMake file builds the Vector dialect interface libraries for `MaskableOpInterface` and `MaskingOpInterface`. It centralizes the repeated `add_mlir_library` shape in a helper function so both generated interface implementations are compiled and linked consistently.

## Important APIs/data structures
- `LLVM_OPTIONAL_SOURCES` lists the two implementation files that may be conditionally referenced by MLIR build machinery.
- `add_mlir_interface_library(name)` constructs an `MLIR${name}` library from `${name}.cpp`.
- `ADDITIONAL_HEADER_DIRS` points consumers at `mlir/Dialect/Vector/Interfaces`.
- `DEPENDS MLIR${name}IncGen` wires each library to its generated interface headers/defs.
- `LINK_LIBS PUBLIC MLIRIR` declares the only direct library dependency in this file.

## Control Flow
The file defines optional sources, declares the helper function, then invokes it twice. Each invocation expands to a separate MLIR library target named `MLIRMaskableOpInterface` or `MLIRMaskingOpInterface`.

## Dependencies
It depends on MLIR's CMake macros, generated `IncGen` targets for each interface, and `MLIRIR`. The generated `.cpp.inc` content included by the corresponding `.cpp` files is not built here directly but is represented through the `DEPENDS` entry.

## Integration Points
The libraries produced here are linked by Vector transform code through the broader `MLIRVectorInterfaces` target. They make the C++ external interface definitions available to dialects and rewrite patterns that reason about masked vector operations.

## Risks
Adding another Vector interface requires both adding the implementation file to `LLVM_OPTIONAL_SOURCES` and invoking `add_mlir_interface_library`; omitting either can produce inconsistent build behavior. The helper assumes the library name, source file, and generated `IncGen` target all share the same stem.

## Test/build signals
A successful MLIR build should produce both interface libraries and find their generated include files. Build failures would likely mention missing `MLIRMaskableOpInterfaceIncGen`, `MLIRMaskingOpInterfaceIncGen`, or unresolved `MLIRIR` linkage.
