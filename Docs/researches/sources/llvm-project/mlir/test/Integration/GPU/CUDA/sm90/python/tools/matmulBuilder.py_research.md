# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/sm90/python/tools/matmulBuilder.py

## Purpose
Builds MLIR modules for Hopper/SM90 CUDA matrix multiplication kernels from Python. It provides two kernel generators: a warp-specialized producer/consumer design and a single-warpgroup multistage design, both targeting f16 inputs and f32 accumulation through TMA and WGMMA NVGPU operations.

## Important APIs and Data Structures
Defines constants for warp size, warpgroup size, register budgets, primary thread IDs, dynamic memref sentinels, and TMA tile sizing. Important APIs are `TmaDescriptorBuilder`, `debug_print`, `get_type_size`, `get_mlir_ty`, `c`, `make_kernel_name`, `generate_matmul_ws`, and `generate_matmul_multistage`. The generated IR uses memrefs for host/device matrices, `!nvgpu.mbarrier.group`, `!nvgpu.warpgroup.accumulator`, `!nvgpu.warpgroup.descriptor`, TensorMap descriptor types, GPU async tokens, and dynamic workgroup memory.

## Control Flow
Both generators assert the supported shape and type contract, allocate device buffers, copy host data to the GPU, construct TMA descriptors, launch a GPU kernel with dynamic shared memory, and copy the result back. The warp-specialized path launches two warpgroups: a producer warpgroup decreases its register budget and streams A/B tiles with TMA into staged shared-memory slots, while a consumer warpgroup increases its register budget, waits on TMA barriers, issues WGMMA, signals done barriers, stores accumulators to shared memory, and cooperatively writes the C tile to global memory. The multistage path uses one warpgroup with a prologue preload, a pipelined main loop that overlaps WGMMA with the next TMA load, and the same shared-memory-to-global epilogue.

## Dependencies
Depends on NumPy for dtype selection and on MLIR Python bindings for `ir`, `arith`, `func`, `gpu`, `memref`, `nvgpu`, `nvvm`, `llvm`, `builtin`, `scf`, `vector`, and `mlir.extras.types`. It assumes the NVGPU/NVVM dialect bindings expose SM90-specific TMA, mbarrier, setmaxregister, and WGMMA operations.

## Integration Points
The file is a Python-side integration helper for CUDA SM90 MLIR tests. Its returned `ir.Module` objects are intended to be compiled by the adjacent NVGPU compiler helper and then JIT-executed through MLIR's execution engine. The generated functions are marked with `llvm.emit_c_interface`, which makes them callable from host-side harness code after lowering.

## Risks
The builders are intentionally narrow: only f16 inputs, f32 outputs, 128x128x64 tiles, and evenly divisible M/N/K are accepted. Barrier parity, staged shared-memory offsets, TensorMap coordinate ordering, and register-budget choices are fragile because they encode hardware scheduling assumptions. The code computes epilogue indices manually and uses raw dynamic shared-memory views, so small layout mistakes could pass verification while producing wrong data at runtime.

## Test and Build Signals
The strongest build signal is `module.operation.verify()` at the end of each generator. Runtime confidence comes from integration tests that instantiate these builders, lower through the NVGPU pipeline, JIT the emitted C interface, and compare matrix results on SM90-capable CUDA hardware.
