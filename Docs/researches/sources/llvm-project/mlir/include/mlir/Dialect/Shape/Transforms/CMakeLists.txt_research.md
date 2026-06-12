# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/Transforms/CMakeLists.txt

## Purpose
Configures generated Shape transform pass declarations, C API bindings, and pass documentation.

## Important APIs/data structures
- Uses `Passes.td` as `LLVM_TARGET_DEFINITIONS`.
- Generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` with prefix `Shape`.
- Adds `MLIRShapeTransformsIncGen` and Shape pass documentation.

## Control flow
CMake invokes TableGen during build generation; transform headers include the generated pass declaration/registration snippets.

## Dependencies
Depends on MLIR TableGen CMake macros and `Passes.td`.

## Integration points
Supports `Shape/Transforms/Passes.h` and any C API pass registration code for Shape transforms.

## Risks
Pass name or prefix drift breaks generated constructor/registration symbols and downstream C API users.

## Test/build signals
Successful generation of pass `.inc` files and pass docs validates this configuration.
