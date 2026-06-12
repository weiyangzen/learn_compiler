# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPUOps.td

## Purpose

`AMDGPUOps.td` defines the AMDGPU dialect operations and common type constraints for AMD-specific GPU functionality that benefits from MLIR-level wrappers over lower-level intrinsics.

## Important APIs and Data Structures

The file defines common constraints such as `AMDGPU_ConcreteVector`, `AnyIntegerOrFloat`, and width-limited DPP types, plus the base `AMDGPU_Op`. Operation families include packed FP8/microfloat extension and truncation (`ext_packed_fp8`, `scaled_ext_packed_matrix`, `scaled_ext_packed`, `packed_trunc_2xfp8`, `packed_scaled_trunc`, `packed_stoch_round_fp8`), buffer operations (`fat_raw_buffer_cast`, raw buffer load/store/atomics), lane permutation/synchronization (`dpp`, `swizzle_bitmode`, `permlane_swap`, `lds_barrier`, `sched_barrier`, `memory_counter_wait`), matrix ops (`mfma`, `wmma`, `dot`, `sparse_mfma`, `sparse_wmma`, scaled MFMA/WMMA), LDS/global transfer ops (`gather_to_lds`, `global_load_async_to_lds`, transpose loads, tensor DMA descriptor/base ops, tensor load/store), in-LDS barrier ops, and `global_prefetch`.

## Control Flow

TableGen consumes these definitions to generate C++ op classes, parsers/printers, verifiers, canonicalizer/folder hooks, traits, memory effects, and assembly formats. At runtime, transformations create AMDGPU ops, verifiers enforce type/attribute constraints, canonicalizers simplify selected operations, and lowering passes convert them to ROCDL/LLVM or target-specific constructs.

## Dependencies

The file includes AMDGPU base, attributes, and types, plus InferType, SideEffect, ViewLike, and OpBase TableGen interfaces. It depends semantically on memrefs, vectors, GPU address spaces, ROCDL-compatible hardware concepts, memory effects, and custom AMDGPU types such as tensor DMA descriptors and barrier state.

## Integration Points

Generated declarations are included by `AMDGPUDialect.h`. The ops are consumed by AMDGPU transformations and conversions, especially AMDGPU-to-ROCDL/LLVM paths. They interoperate with generic `gpu`, `vector`, `memref`, and `arith` dialects while exposing AMD-specific hardware features.

## Risks

Many operations encode chipset-specific behavior and require strict verifier coverage. Raw buffer and tensor DMA operations involve address spaces, bounds behavior, offsets, padding, and memory effects that can affect correctness. Matrix op type/dimension combinations must match available hardware intrinsics. Textual assembly formats and enum attributes are compatibility-sensitive.

## Test and Build Signals

Build signals include successful TableGen generation of AMDGPU op declarations/definitions and documentation. Test signals include parsing/printing all custom assembly forms, verifier rejection of invalid type/dimension/attribute combinations, canonicalizer/folder behavior where declared, and lowering tests for buffer, DPP, MFMA/WMMA, tensor DMA, barrier, and prefetch operations.
