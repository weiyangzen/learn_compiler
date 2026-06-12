# Research: sources/llvm-project/mlir/lib/Dialect/GPU/CMakeLists.txt

## Purpose
This CMake file defines the main GPU dialect and GPU transform libraries and adds GPU transform ops, pipelines, and utilities subdirectories.

## Important APIs/data structures
Targets include `MLIRGPUDialect` and object library `MLIRGPUTransforms`. `MLIRGPUDialect` compiles GPU IR and interface implementation sources. `MLIRGPUTransforms` compiles a broad set of GPU transform implementation files such as all-reduce lowering, async region rewriting, deallocation interface support, memref decomposition, barrier elimination, ID rewriting, kernel outlining, memory promotion, binary/module target attachment, shuffle/subgroup lowering, and target attachment helpers.

## Control flow
CMake first declares the core dialect library with generated op/attribute/enum/interface dependencies and public link libraries. It then declares GPU transforms as an object dialect library with transform source files, generated pass/enum dependencies, and many public dialect/target dependencies. Finally it adds `TransformOps`, `Pipelines`, and `Utils` subdirectories.

## Dependencies
The dialect target links Arith, DLTI, control-flow/function interfaces, infer int range, IR, Math, MemRef, side-effect interfaces, and Support. The transforms target links AMDGPU, affine utils, Arith, Async, Bufferization, DataLayoutInterfaces, ExecutionEngineUtils, GPU dialect/utils, Index, LLVM, MemRef, NVVM/ROCDL/SPIRV/XeVM dialect or target libraries, Pass, SCF, SideEffectInterfaces, Support, TransformUtils, and Vector.

## Integration points
This is the build integration point for GPU IR and most GPU transformation passes. The core dialect is consumed by GPU-aware MLIR pipelines, while the transforms object library feeds pass libraries/tools that lower or optimize GPU code and attach compilation targets.

## Risks
The transforms target has a large dependency surface across target backends; missing or stale dependencies are likely to show as component-build link failures. Because it is an object library, consumers must link required dependencies correctly. Adding/removing transform sources or generated pass definitions requires keeping this file synchronized.

## Test/build signals
Successful builds of `MLIRGPUDialect` and `MLIRGPUTransforms` validate generated GPU artifacts and backend link dependencies. GPU dialect verifier tests, GPU transform pass tests, and target attachment/lowering tests exercise the declared sources.
