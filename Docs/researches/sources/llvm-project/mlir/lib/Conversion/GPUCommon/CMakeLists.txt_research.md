# Research: sources/llvm-project/mlir/lib/Conversion/GPUCommon/CMakeLists.txt

## Purpose
This build file defines the shared GPU runtime and GPU operation lowering conversion library used by multiple GPU lowering targets.

## Important APIs/data structures
The declared conversion library is `MLIRGPUToGPURuntimeTransforms`. Sources include attribute conversion, GPU operation lowering, GPU-to-LLVM runtime conversion, index intrinsic lowering, and pass implementation files. It depends on generated conversion pass declarations.

## Control flow
CMake collects the common implementation sources, lists extra include roots for conversion headers, declares tablegen dependencies, and links the MLIR dialect/conversion libraries needed by GPU host and device lowering.

## Dependencies
The public link list includes Arith/Async/ControlFlow/Func/MemRef/Vector conversion support, GPU and LLVM dialects, GPU transforms, SPIR-V attribute conversion, LLVM common conversion, pass infrastructure, transform utilities, and support libraries.

## Integration points
NVVM, LLVM-SPV, and host runtime conversion code include headers from this directory and link this library for reusable patterns such as `GPUFuncOpLowering`, printf lowering, dynamic shared memory lowering, index intrinsic helpers, and runtime-call conversion.

## Risks
Because this is a shared library boundary, missing link dependencies can break unrelated GPU conversion targets. Adding a new common lowering source requires updating this file; adding target-specific dependencies here can also over-couple all GPU conversions.

## Test/build signals
A successful build of this target verifies that common GPU lowering utilities compile and link with all required dialects. Downstream builds of GPUToNVVM, GPUToLLVMSPV, and GPU runtime conversion provide additional integration signals.
