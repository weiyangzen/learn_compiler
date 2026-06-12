# Research: sources/llvm-project/mlir/lib/Tools/mlir-tblgen/CMakeLists.txt

## Purpose
This CMake file builds the static `MLIRTblgenLib` library that backs the standalone `mlir-tblgen` driver.

## Important APIs/data structures
It uses `llvm_add_library(MLIRTblgenLib STATIC MlirTblgenMain.cpp ...)`, disables linking against the LLVM dylib, links the `TableGen` LLVM component and public `MLIRTableGen`, checks MLIR link libraries, and installs the library.

## Control Flow
CMake declares the static library with the same dependency style noted for `lib/TableGen`, validates link libraries with `mlir_check_all_link_libraries`, and registers the target for installation.

## Dependencies
The target depends on LLVM TableGen support and MLIR TableGen generator infrastructure. The additional header directory exposes public tool headers under `mlir/Tools/mlir-tblgen`.

## Integration Points
Standalone tool binaries link this library to call `MlirTblgenMain`. The explicit static-library and dylib settings are important for TableGen generator registration behavior.

## Risks
Generator registration and TableGen linkage are sensitive to static initialization and library composition. Changing this target to a normal shared/dylib-linked library could alter registration or duplicate-symbol behavior.

## Test/build signals
Build signals include successful static library creation, link-library validation, and install target generation. Generator tests exercise the runtime effects indirectly by invoking `mlir-tblgen`.
