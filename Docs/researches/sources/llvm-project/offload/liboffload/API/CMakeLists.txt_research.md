# Research: sources/llvm-project/offload/liboffload/API/CMakeLists.txt

## Purpose
This CMake file generates liboffload API headers and support include files from TableGen definitions, optionally formatting them with clang-format.

## Important APIs and Data Structures
It sets `LLVM_TARGET_DEFINITIONS` to `OffloadAPI.td`, defines macro `offload_tablegen`, tracks `files_to_copy`, creates generated files for `OffloadAPI.h`, `OffloadEntryPoints.inc`, `OffloadFuncs.inc`, `OffloadImplFuncDecls.inc`, and `OffloadPrint.hpp`, and defines targets `OffloadGenerate` and `OffloadAPI`.

## Control Flow
Generated files are first emitted under `generated/*.gen`. If `clang-format` exists in `LLVM_TOOLS_BINARY_DIR`, each file is formatted in place and copied to the binary directory; otherwise CMake warns and copies unformatted output. Per-file custom targets are added as dependencies of `OffloadAPI`.

## Dependencies
It depends on the LLVM TableGen CMake infrastructure, the OFFLOAD tablegen backend, `OffloadAPI.td`, CMake copy commands, and optionally `clang-format`.

## Integration Points
The `liboffload` build consumes generated public headers and implementation include fragments. The top-level offload CMake adds `tools/offload-tblgen` before building liboffload so these generation steps can run.

## Risks
CMake byproduct tracking is handled through temporary generated files and copy commands; incorrect dependencies can cause stale generated headers. Missing clang-format changes formatting but not generation.

## Test and Build Signals
The `OffloadGenerate` and `OffloadAPI` targets are the direct build signals. Downstream compilation of liboffload against the generated headers validates correctness.
