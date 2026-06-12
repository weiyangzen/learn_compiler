# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/TransformOps/NVGPUTransformOps.cpp

## Purpose
This file implements NVGPU transform dialect operations and their registration. It connects transform ops to NVGPU/NVVM conversion patterns, async-copy grouping, shared-memory copy pipelining, direct `linalg.matmul` to `nvgpu.mma.sync` rewriting, and Hopper TMA rewrites for `linalg.copy`.

## Important APIs/data structures
- `ApplyNVGPUToNVVMConversionPatternsOp::populatePatterns` configures an `LLVMTypeConverter` for NVGPU-specific types including `DeviceAsyncTokenType`, `MBarrierTokenType`, `WarpgroupAccumulatorType`, `MBarrierGroupType`, `WarpgroupMatrixDescriptorType`, and `TensorMapDescriptorType`.
- `CreateAsyncGroupsOp::applyToOne` delegates to `nvgpu::createAsyncGroups`.
- `PipelineSharedMemoryCopiesOp::applyToOne` delegates to `pipelineForSharedCopies` and returns the rewritten `scf.for`.
- `MmaSyncBuilder` maps supported `linalg::MatmulOp` shapes/types to `nvgpu::MmaSyncOp` plus supporting per-lane memref loads/stores.
- `HopperBuilder` and `CopyBuilder` build TMA descriptors, mbarriers, `nvgpu.tma.async.load`, barrier arrival, wait parity, and erase replaced copies.
- `NVGPUTransformDialectExtension` registers generated NVGPU transform ops and declares generated dialect dependencies.

## Control Flow
Conversion-pattern population first adds common GPU conversions, then custom NVGPU type conversions, then calls `populateNVGPUToNVVMConversionPatterns`. Shared-memory pipelining identifies stage-0 global-to-shared copies and their backward slices, schedules other loop-body operations at the requested depth, annotates async waits with groups-in-flight counts, and optionally predicates async copies for non-peeled epilogues.

The matmul rewrite checks for a plain `linalg::MatmulOp`, creates a lane id from `gpu.thread_id x`, builds operand/result distributed loads using hardcoded NVIDIA lane layouts, emits `nvgpu.mma.sync`, stores the result fragments, and erases the original matmul. The TMA rewrite validates that all payload ops are `linalg::CopyOp` under the same `gpu.launch`, creates host-side tensor map descriptors at launch insertion point, emits a shared-memory mbarrier and thread-0 predicated TMA loads, waits on parity, and erases the copy ops.

## Dependencies
The file depends on MLIR transform infrastructure, SCF pipelining, slice analysis, affine expression helpers, GPU/NVGPU/NVVM dialects, linalg, memref, vector, arith, LLVM type conversion, and NVGPU transform utilities. Generated op declarations are included from `NVGPUTransformOps.cpp.inc`.

## Integration Points
This is the implementation bridge for NVGPU transform dialect users. It integrates with lowering through `ApplyNVGPUToNVVMConversionPatternsOp`, with loop scheduling through `scf::pipelineForLoop`, with NVGPU transform utilities through `createAsyncGroups`, and with the transform dialect extension registry through `registerTransformDialectExtension`.

## Risks
Several paths intentionally support narrow cases: pipelining rejects nested region operations, matmul rewrite only handles fixed `{16,8,4}` f32/TF32 and `{16,8,16}` f16 shapes, and TMA rewrite assumes 2D memrefs plus a common enclosing `gpu.launch`. There is also a likely bug in `isStoreToShared`: it returns `storeType || hasSharedMemorySpace(storeType)`, which accepts any non-null memref type instead of requiring shared memory. Hopper/TMA helpers hardcode thread 0 as loader and use a fixed retry tick count, so behavioral and performance assumptions are target-specific.

## Test/build signals
Build coverage comes from the transform dialect target that includes this source and generated transform-op inc files. Useful behavioral tests should exercise NVGPU-to-NVVM type conversion, async-copy grouping through transform ops, shared-memory loop pipelining with and without epilogue peeling, supported/unsupported matmul rewrites, and TMA rewrite validation for mixed launch parents or non-copy payloads.
