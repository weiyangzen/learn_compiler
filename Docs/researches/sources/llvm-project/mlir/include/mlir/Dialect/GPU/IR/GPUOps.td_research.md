# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/IR/GPUOps.td

## Purpose
Defines the GPU dialect operation set, covering GPU launch/module/function structure, hardware id queries, synchronization, async memory operations, subgroup collectives, MMA operations, sparse library handle operations, and warp-region execution.

## Important APIs/data structures
Core ops include `gpu.func`, `gpu.module`, `gpu.binary`, `gpu.launch`, `gpu.launch_func`, `gpu.return`, and `gpu.terminator`. Hardware query ops include cluster, block, grid, thread, global, subgroup, and lane id/size ops. Other major groups are `gpu.wait`, `gpu.alloc/dealloc/memcpy/memset`, `gpu.barrier`, `gpu.all_reduce`, `gpu.subgroup_reduce`, `gpu.shuffle`, `gpu.rotate`, MMA ops, sparse descriptor/SpMV/SpMM/SDDMM/SpGEMM ops, `gpu.warp_execute_on_lane_0`, `gpu.subgroup_broadcast`, and `gpu.ballot`.

## Control flow
TableGen declares operands, results, regions, traits, builders, verifiers, folders, canonicalizers, and custom assembly. `gpu.launch` bodies carry region arguments for ids and sizes; outlining produces `gpu.func` inside `gpu.module`, launched through `gpu.launch_func`. Async ops model dependency flow with `!gpu.async.token`.

## Dependencies
Includes GPU base, compilation attributes/interfaces, mapping attributes, region/symbol/data-layout/function/infer/side-effect interfaces, and common type constraints.

## Integration points
Passes in GPU transforms outline launches, lower modules to binaries, rewrite subgroup ops, map loops, and lower target-specific GPU ops. Translation consumes `gpu.binary` and `gpu.launch_func`; sparse ops are intended for library lowering such as cuSparse.

## Risks
Many ops rely on custom parsers/verifiers outside this file; operand segment sizes and async token placement must match generated assumptions. Launch cluster support is target-specific. Sparse enum literals mirror external library values. Barrier and subgroup convergence rules can cause undefined behavior if transformations move or duplicate ops unsafely.

## Test/build signals
ODS generation should emit op classes, enums, and attributes. Parser/verifier tests should cover launch syntax, region argument counts, async forms, collectives, barriers, MMA type constraints, sparse handles, and symbol resolution. Lowering tests should validate outlining, binary emission, and target-specific conversions.
