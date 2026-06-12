# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/CMakeLists.txt

## Purpose
Configures top-level Linalg include-tree generation for IR, transform ops, pass declarations, C API pass wrappers, and pass documentation.

## Important APIs/data structures
- Adds `IR` and `TransformOps` subdirectories.
- Sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`.
- Generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` for Linalg passes.
- Defines `MLIRLinalgPassIncGen`.
- Generates pass documentation as `LinalgPasses`.

## Control flow
CMake processes subdirectories first, then emits TableGen pass artifacts and documentation from `Passes.td`.

## Dependencies
Depends on MLIR CMake macros and the Linalg `Passes.td` file outside this listed subset. The IR subdirectory listed in this work item contributes generated dialect, op, enum, attribute, and interface artifacts.

## Integration points
This file is the top-level hook that makes Linalg IR and transform op generated headers available to the larger MLIR build, and exposes Linalg pass registration/C API artifacts.

## Risks
Subdirectory order matters when generated headers depend on IR artifacts. Changes to pass TableGen names or prefixes can break downstream include names and C API symbols.

## Test/build signals
Successful CMake generation of `MLIRLinalgPassIncGen` and successful processing of `IR`/`TransformOps` are the direct build signals. Pass documentation generation validates TableGen parseability.
