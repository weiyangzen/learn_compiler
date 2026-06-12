# Research: sources/llvm-project/mlir/test/Examples/NVGPU/Ch1.py

Purpose
Chapter 1 demonstrates a 2D SAXPY GPU kernel authored with NVDSL and verified against NumPy.

Important APIs/data structures
It uses `NVDSL.mlir_func`, `NVDSL.mlir_gpu_launch`, `gpu.alloc`, `gpu.memcpy`, async tokens, `memref.load`, `memref.store`, and operator-overloaded arithmetic.

Control flow
The `saxpy` function allocates device copies of `x` and `y`, copies inputs to the GPU, launches a grid over rows and threads over columns, computes `y += x * alpha`, copies `y` back, and waits. Module-level code initializes NumPy arrays and verifies the result.

Dependencies
It depends on MLIR Python bindings, CUDA runtime support library, NumPy, and `tools.nvdsl`.

Integration points
The example tests Python-to-MLIR memref ABI conversion, GPU dialect memory operations, and NVVM lowering through the NVDSL compiler wrapper.

Risks
Numerical tolerance is relaxed for GPU float behavior. The code assumes fixed `M=256`, `N=32` shapes reflected into generated memref types.

Test/build signals
Runtime mode prints `PASS`; dump mode checks async allocation/copies, launch body loads, `arith.mulf`, `arith.addf`, store, and copy-back.
