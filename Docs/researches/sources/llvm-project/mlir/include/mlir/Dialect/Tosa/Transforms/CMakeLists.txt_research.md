# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/Transforms/CMakeLists.txt

## Purpose
Configures TableGen generation for TOSA transform pass declarations, pass enums, C API wrappers, and pass documentation.

## Important APIs/Data Structures
The build definitions set `LLVM_TARGET_DEFINITIONS` to `Passes.td`, generate `Passes.h.inc`, `PassesEnums.h.inc`, `PassesEnums.cpp.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc`, create the `MLIRTosaPassIncGen` target, and generate pass docs named `TosaPasses`.

## Control Flow
CMake configures generation steps in order. TableGen consumes `Passes.td`; generated `.inc` files are included by headers and implementation files elsewhere. Documentation generation also consumes the same TableGen source.

## Dependencies
Depends on MLIR CMake macros such as `mlir_tablegen`, `add_mlir_dialect_tablegen_target`, and `add_mlir_doc`, and on the local `Passes.td` file.

## Integration Points
The generated pass declaration include is consumed by `Passes.h`; enum include files are used by pass option implementations; C API generated files support external registration bindings. The target becomes a build dependency for TOSA transform libraries.

## Risks
Incorrect generation names or target names break include paths and pass registration. Since generated files are included by C++ headers, stale or missing generation dependencies can appear as compile errors outside this directory.

## Test/Build Signals
Primary signal is a successful MLIR CMake/TableGen build. Documentation generation failures and missing `Passes.h.inc` or C API include errors indicate problems in this file or `Passes.td`.
