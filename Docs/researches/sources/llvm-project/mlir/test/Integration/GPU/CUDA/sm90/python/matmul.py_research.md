# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/sm90/python/matmul.py

## Purpose
This Python integration test generates, compiles, JIT-runs, and verifies Hopper SM90 GEMM kernels for both multistage and warp-specialized NVGPU algorithms across a short matrix-size/stage matrix.

## Important APIs/Data Structures
Key functions are `generate_matmul`, `matmul`, `test_long`, and `test_short`. The file imports local `tools.nvgpucompiler` and `tools.matmulBuilder`; it uses `matmulBuilder.generate_matmul_ws`, `matmulBuilder.generate_matmul_multistage`, and `matmulBuilder.make_kernel_name`. Runtime data is managed with numpy arrays and MLIR runtime ranked memref descriptors.

## Control Flow
The RUN line executes the script with `SUPPORT_LIB=%mlir_cuda_runtime`. `test_short` runs at module end and iterates over stages `[1, 3]`, `M` values `[128, 512]`, `N=[128]`, and `K=[64, 256]`, invoking both multistage and warp-specialized kernels. Each `matmul` call computes the number of stages, prints configuration, calls `generate_matmul` to build/verify/compile a module, allocates random inputs and zero output, invokes the generated kernel by name, optionally prints results, compares against numpy matmul unless disabled, and prints `PASS`.

## Dependencies
It depends on CUDA SM90 runtime support, `%mlir_cuda_runtime`, numpy, ctypes, MLIR runtime bindings, and local Python tools for compiler and matmul IR generation. The `tools.matmulBuilder` dependency is outside this work item's listed files, so this report only notes its consumed interface.

## Integration Points
This test is a full-stack Python path for generated NVGPU matmul kernels: builder -> MLIR verification -> NVGPU lowering pipeline -> execution engine -> CUDA runtime -> numpy validation.

## Risks
Compilation and execution are hardware-intensive and SM90-specific. Random inputs plus floating-point tolerances can expose numerical differences. `test_long` is intentionally not run by default because it is much more expensive.

## Test/Build Signals
FileCheck expects a sequence of printed GEMM configurations for multistage and warp-specialized variants and `PASS` after each run. Failures come from missing support library, compilation/JIT errors, kernel invocation errors, or numpy `assert_allclose`.
