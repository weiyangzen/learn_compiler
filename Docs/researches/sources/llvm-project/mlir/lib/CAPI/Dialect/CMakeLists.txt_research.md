# Research: sources/llvm-project/mlir/lib/CAPI/Dialect/CMakeLists.txt

## Purpose
This CMake file declares the per-dialect MLIR C API libraries. Each `add_mlir_upstream_c_api_library` target groups one dialect registration/source file with optional pass wrapper sources and links it to the corresponding C++ dialect and transform libraries.

## Important APIs/data structures
Important CMake data includes 48 `MLIRCAPI*` targets such as `MLIRCAPIAffine`, `MLIRCAPIAMDGPU`, `MLIRCAPIArith`, `MLIRCAPIArmNeon`, `MLIRCAPIArmSME`, `MLIRCAPIArmSVE`, `MLIRCAPIAsync`, `MLIRCAPIBufferization`, `MLIRCAPIComplex`, `MLIRCAPIControlFlow`, `MLIRCAPIDLTI`, `MLIRCAPIEmitC`, `MLIRCAPIFunc`, `MLIRCAPIGPU`, `MLIRCAPIIndex`, `MLIRCAPIIRDL`, `MLIRCAPILinalg`, `MLIRCAPILLVM`, `MLIRCAPIMath`, `MLIRCAPIMemRef`, and 28 more. Each block may include source files, `PARTIAL_SOURCES_INTENDED`, generated `DEPENDS` targets, and `LINK_LIBS PUBLIC` entries such as `MLIRCAPIIR`, dialect libraries, transform libraries, and `MLIRPass`.

## Control Flow
Configuration proceeds top to bottom, creating one target per dialect family. There is no runtime control flow, but target order and generated dependencies determine whether pass-generated include fragments are available before compilation.

## Dependencies
The file depends on the root CAPI wrapper function and names many C++ MLIR dialect/transform libraries plus generated pass include targets. Because the listed source files are partial C API surfaces, the `PARTIAL_SOURCES_INTENDED` marker is repeated intentionally.

## Integration Points
This is the build integration point for nearly all CAPI dialect files in this work item. It also appends these libraries to the root global aggregate through the wrapper function.

## Risks
Risks include wrong dialect library linkage, missing generated pass dependencies, duplicate metadata (`PARTIAL_SOURCES_INTENDED` appears twice in the MemRef block), and adding a source without updating the correct target block. Link errors often reveal missing transform or pass libraries.

## Test/build signals
A healthy build configures all `MLIRCAPI*` targets, generates required pass `.inc` files, compiles each listed CAPI source, links all per-dialect libraries, and optionally embeds them into `MLIR-C` through the root aggregate.

