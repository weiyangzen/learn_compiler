# Research: sources/llvm-project/mlir/test/Examples/NVGPU/Ch0.py

Purpose
Chapter 0 is a minimal NVDSL example that builds and runs an MLIR function containing a GPU launch that prints per-thread values.

Important APIs/data structures
It uses `NVDSL.mlir_func`, `NVDSL.mlir_gpu_launch`, `gpu.thread_id`, `gpu.printf`, and overloaded arithmetic from `tools.nvdsl`.

Control flow
The decorated `main` function captures `alpha`, creates a launch with one block of four threads, computes `alpha + tidx`, and prints from each GPU thread. At module level it calls `main(100)`.

Dependencies
It depends on MLIR Python GPU dialect bindings, `tools.nvdsl`, `SUPPORT_LIB=%mlir_cuda_runtime`, and optionally SM90 CUDA execution.

Integration points
When SM90 tests are enabled, lit executes the kernel; otherwise it sets `MLIR_NVDSL_PRINT_IR=1` and checks generated IR.

Risks
Runtime output ordering can be GPU-dependent, though the small one-block launch is checked line-wise. The fallback IR check depends on printer details.

Test/build signals
`FileCheck` expects four `GPU thread` lines or a `DUMPIR` function with `gpu.launch`, `arith.addi`, and `gpu.printf`.
