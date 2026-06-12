# Research: sources/llvm-project/mlir/lib/Tools/mlir-query/CMakeLists.txt

## Purpose
This CMake file builds the reusable `MLIRQueryLib` library for the `mlir-query` tool support code.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to `lineeditor` and declares `add_mlir_library(MLIRQueryLib MlirQueryMain.cpp ...)`. The library exposes headers under `${MLIR_MAIN_INCLUDE_DIR}/mlir/Tools/mlir-query` and links publicly against `MLIRQuery`.

## Control Flow
CMake first records the LLVM component dependency, then defines the MLIR library target with one implementation source and its public link dependency.

## Dependencies
The explicit LLVM component dependency is `lineeditor`, matching the interactive query loop in `MlirQueryMain.cpp`. The public MLIR dependency is `MLIRQuery`.

## Integration Points
Tool binaries can link `MLIRQueryLib` to reuse `mlirQueryMain`. The additional header directory points consumers at the public tool header path.

## Risks
If `MlirQueryMain.cpp` grows dependencies outside `MLIRQuery` or LLVM line editor support, this target may need additional link libraries. Public linkage means downstream targets inherit `MLIRQuery`.

## Test/build signals
The key build signal is successful creation and linkage of `MLIRQueryLib`. Interactive behavior depends on the line editor component being available.
