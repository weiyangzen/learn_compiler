# Research: sources/llvm-project/mlir/test/Examples/NVGPU/Ch4.py

Purpose
Chapter 4 implements a multistage tiled GEMM pipeline using TMA and warpgroup MMA.

Important APIs/data structures
Important helpers are `partition_shape`, `tma_load`, `initialize`, `prologue`, `mainloop`, `epilogue`, `TMA`, `Mbarriers`, `WGMMAMatrix`, and `nvvm.WgmmaWaitGroupSyncOp`.

Control flow
The kernel maps outer M/N tiles to block IDs, initializes one mbarrier per stage, prefetches TMA descriptors, fills initial pipeline stages, iterates over K tiles with `scf.ForOp`, waits for the current stage, performs WGMMA, schedules a later TMA load when in range, flips parity at stage wrap, synchronizes WGMMA, and stores through shared memory to global output.

Dependencies
It depends on MLIR Python GPU, SCF, NVGPU, NVVM, memref through NVDSL, NumPy, and CUDA runtime support.

Integration points
This is a Python-authored integration test for multistage Hopper lowering and dynamic shared memory staging.

Risks
Stage count, parity handling, offsets, and transaction sizes are tightly coupled. A small arithmetic change can deadlock or corrupt results on hardware.

Test/build signals
The test checks `PASS` or detailed dumped IR containing stage initialization, prologue loops, parity waits, TMA reloads, WGMMA, and epilogue stores.
