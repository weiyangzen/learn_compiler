# Research: sources/llvm-project/mlir/lib/ExecutionEngine/CMakeLists.txt

## Purpose
This CMake file defines MLIR execution-engine libraries and optional runtime wrapper shared libraries. It keeps heavy JIT infrastructure out of `libMLIR.so` while providing CPU, async, Arm, CUDA, ROCm, SYCL, Level Zero, SPIR-V CPU, Vulkan, float16, APFloat, and runner utility targets when enabled.

## Important APIs/data structures
- `LLVM_OPTIONAL_SOURCES` lists execution-engine and runtime wrapper sources.
- `MLIRExecutionEngineUtils` builds `OptUtils.cpp` as a lighter utility library included in `libMLIR.so`.
- `MLIRExecutionEngine` builds `ExecutionEngine.cpp` with ORC JIT and LLVM codegen dependencies.
- `MLIRJitRunner` builds `JitRunner.cpp`.
- Shared runtime targets include `mlir_float16_utils`, `mlir_apfloat_wrappers`, `mlir_c_runner_utils`, `mlir_runner_utils`, `mlir_async_runtime`, `mlir_arm_sme_abi_stubs`, `mlir_arm_runner_utils`, and optional GPU/runtime targets.
- Feature flags such as `MLIR_ENABLE_EXECUTION_ENGINE`, `LLVM_ENABLE_PIC`, `MLIR_ENABLE_CUDA_RUNNER`, `MLIR_ENABLE_CUDA_CUSPARSE`, `MLIR_ENABLE_CUDA_CUSPARSELT`, `MLIR_ENABLE_ROCM_RUNNER`, `MLIR_ENABLE_SYCL_RUNNER`, `MLIR_ENABLE_LEVELZERO_RUNNER`, `MLIR_ENABLE_SPIRV_CPU_RUNNER`, and `MLIR_ENABLE_VULKAN_RUNNER` control target creation.

## Control Flow
CMake first defines optional source inventory and the lightweight optimization utility library. If `MLIR_ENABLE_EXECUTION_ENGINE` is false, it returns early. Otherwise it configures optional JIT event listener libraries, builds execution engine and JIT runner targets, and conditionally builds shared support libraries when PIC is enabled. Optional CUDA, ROCm, SYCL, Level Zero, SPIR-V CPU, and Vulkan sections discover SDKs/libraries, set compile definitions, add include directories, and link runtime wrappers.

## Dependencies
The execution engine links ORC JIT, JITLink, native codegen, LLVM optimization components, and MLIR LLVM translation/dialect libraries. Runtime wrappers depend on platform SDKs such as CUDA, cuSPARSE, cuSPARSELt, ROCm HIP, Level Zero, SYCL, and Vulkan when enabled. Several shared libraries disable PCH reuse or adjust symbol visibility to reduce ODR conflicts when dynamically loaded.

## Integration Points
This file is the build integration point for the runtime C ABI libraries consumed by MLIR JIT tests and tools. `MLIRJitRunner` links all dialect libraries and parser/translation support. GPU runner options expose `mlir_cuda_runtime`, `mlir_rocm_runtime`, `mlir_sycl_runtime`, `mlir_levelzero_runtime`, and `mlir_vulkan_runtime` for generated code to call.

## Risks
Feature-dependent SDK discovery can fail configuration with fatal or send-error messages. Shared runtime libraries intentionally avoid exporting some dependency symbols; changing visibility/link options can reintroduce ODR problems under `dlopen`. The CUDA/cuSPARSE/cuSPARSELt sections depend on toolkit versions and optional headers. Platform-specific APFloat linking differs between runner utility targets.

## Test/build signals
Key signals are successful target configuration under enabled feature matrices, successful shared-library builds with PIC, and JIT/runtime tests resolving exported C ABI symbols. CUDA, ROCm, SYCL, Level Zero, SPIR-V CPU, Vulkan, Arm, async, APFloat, and runner utilities each require feature-specific build/test coverage.
