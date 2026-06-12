# Research: sources/llvm-project/mlir/test/Examples/NVGPU/Ch5.py

Purpose
Chapter 5 implements a warp-specialized GEMM where separate warpgroups handle TMA production and WGMMA consumption.

Important APIs/data structures
It defines `Warpgroup` use sites, `producer_loop`, `consumer_loop`, `switch_phase`, `Mbarriers` for TMA and MMA, `TMA`, `WGMMAMatrix`, and NVVM `setmaxregister` controls.

Control flow
The host function creates device buffers and TMA descriptors, launches 256 threads, builds a producer warpgroup and consumer warpgroup, initializes TMA/MMA barriers, runs the producer loop to wait on MMA barriers and issue TMA loads, and runs the consumer loop to wait on TMA barriers, execute WGMMA, signal MMA completion, then perform the epilogue.

Dependencies
It depends on MLIR Python GPU/SCF/NVGPU/NVVM bindings, NumPy, CUDA runtime, and `tools.nvdsl`.

Integration points
The file tests control-flow specialization by warpgroups and register allocation hints in generated NVGPU/NVVM IR.

Risks
Barrier ordering, phase switching, and `primary_thread` group assignment are correctness-critical. The code is specialized for Hopper/SM90 capabilities.

Test/build signals
Runtime expects `PASS`; dump mode checks producer/consumer `scf.if` regions, `setmaxregister`, mbarrier waits/arrives, TMA loads, WGMMA, and epilogue stores.
