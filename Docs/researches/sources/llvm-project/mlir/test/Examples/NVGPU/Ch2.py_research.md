# Research: sources/llvm-project/mlir/test/Examples/NVGPU/Ch2.py

Purpose
Chapter 2 extends the SAXPY example to use Hopper Tensor Memory Accelerator loads and mbarriers.

Important APIs/data structures
It uses NVDSL `TMA`, `Mbarriers`, `get_type_size`, `get_dynamic_shared_memory`, `nvgpu.tma.create.descriptor`, `nvgpu.tma.async.load`, and `nvgpu.mbarrier` operations.

Control flow
The host function performs GPU allocation/copy setup, creates TMA descriptors for `x` and `y`, computes dynamic shared memory size, and launches a kernel. Thread 0 initializes the barrier, issues TMA loads into shared memory, arrives with expected transaction size, all threads wait, then each thread performs SAXPY from shared memory into global output.

Dependencies
It depends on MLIR Python GPU/NVGPU/SCF/arith/memref/vector bindings, NumPy, CUDA runtime support, and `tools.nvdsl`.

Integration points
This is an integration test for NVGPU TMA descriptor generation and dynamic shared memory views in Python-authored IR.

Risks
Correctness depends on exact byte offsets and transaction counts for shared memory regions. It is SM90-specific for runtime mode.

Test/build signals
The test expects `PASS` or dumped IR containing TMA descriptors, mbarrier init/arrive/wait, shared memory views, async TMA loads, and final stores.
