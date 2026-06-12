# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Linking/ModuleCombiner/CMakeLists.txt

## Purpose
This CMake file defines the library target for the SPIR-V module combiner implementation.

## Important APIs/data structures
It declares `MLIRSPIRVModuleCombiner` via `add_mlir_dialect_library`, compiling `ModuleCombiner.cpp`. Public link dependencies are `MLIRIR`, `MLIRSPIRVDialect`, and `MLIRSupport`.

## Control flow
CMake adds the SPIR-V include directory, compiles the combiner implementation, and exposes the resulting library for downstream tools or passes that need to merge `spirv.module` operations.

## Dependencies
The target depends on MLIR IR, SPIR-V dialect operations/types, and MLIR support utilities. There is no generated TableGen dependency declared here.

## Integration points
The target packages `mlir::spirv::combine`, which can be used by linkers or tool pipelines that need to compose multiple SPIR-V modules.

## Risks
The link list must track implementation includes. If `ModuleCombiner.cpp` starts using additional dialects or pass infrastructure, missing link dependencies may surface as build failures.

## Test/build signals
Successful build of `MLIRSPIRVModuleCombiner` is the direct signal. Linker-level tests should exercise symbol renaming, conflict handling, VCE compatibility checks, and deduplication behavior.
