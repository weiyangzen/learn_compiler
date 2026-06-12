# Research: sources/llvm-project/mlir/lib/Conversion/AMDGPUToROCDL/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRAMDGPUToROCDL` conversion library that builds `AMDGPUToROCDL.cpp`. It wires the AMDGPU-to-ROCDL pass implementation into MLIR's conversion library graph.

## Important APIs/data structures

- `add_mlir_conversion_library(MLIRAMDGPUToROCDL ...)` declares the conversion library target.
- `ADDITIONAL_HEADER_DIRS` points consumers at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Conversion/AMDGPUToROCDL`.
- `DEPENDS MLIRConversionPassIncGen` ensures generated pass declarations are available before compilation.
- `LINK_COMPONENTS Core` links the required LLVM support component.
- `LINK_LIBS PUBLIC` exposes dialect and conversion-library dependencies to downstream targets.

## Control Flow

CMake configures a single target with `AMDGPUToROCDL.cpp` as its source. The generated pass include dependency is declared before linking, then the target publicly links AMDGPU dialect/utilities, GPU runtime transforms, LLVM common conversion support, LLVM/ROCDL dialects, pass infrastructure, and transforms.

## Dependencies

The target depends on `MLIRAMDGPUDialect`, `MLIRAMDGPUUtils`, `MLIRGPUToGPURuntimeTransforms`, `MLIRLLVMCommonConversion`, `MLIRLLVMDialect`, `MLIRPass`, `MLIRROCDLDialect`, and `MLIRTransforms`. These match the implementation's use of AMDGPU ops/utilities, memref/LLVM conversion helpers, ROCDL intrinsic ops, and pass registration.

## Integration Points

The resulting library is consumed by MLIR conversion pipelines and tools that include AMDGPU-to-ROCDL lowering. Public link libraries make the dialect and conversion dependencies available to targets that link this conversion library.

## Risks

Missing or stale link dependencies will surface as compile/link failures when `AMDGPUToROCDL.cpp` references generated pass classes, dialect ops, or conversion utilities. Overly broad public dependencies increase coupling, but most listed libraries correspond directly to public APIs used by the conversion implementation.

## Test/build signals

The primary signal is that the `MLIRAMDGPUToROCDL` target configures, compiles, and links. Integration tests that run the conversion pass also validate that `MLIRConversionPassIncGen` and the ROCDL/AMDGPU dialect libraries are linked correctly.
