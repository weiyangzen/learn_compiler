# Research: sources/llvm-project/mlir/lib/Conversion/NVGPUToNVVM/NVGPUToNVVM.cpp

## Purpose
This file lowers NVGPU dialect operations to NVVM and LLVM dialect operations. It covers tensor-core MMA operations, sparse MMA inline assembly, ldmatrix, device async copy groups, mbarriers, TMA descriptor/load/store/fence/prefetch operations, warpgroup MMA, fragmented accumulator storage, reciprocal approximation, and NVGPU-specific type and address-space conversions.

## Important APIs/data structures
- `ConvertNVGPUToNVVMPass` configures `LLVMTypeConverter`, NVGPU type conversions, legal dialects, SCF type conversion, and partial conversion.
- `populateNVGPUToNVVMConversionPatterns` registers all operation lowerings.
- `nvgpu::populateCommonGPUTypeAndAttributeConversions` maps GPU memory spaces to NVVM address spaces.
- MMA helpers include `inferIntrinsicResultType`, `convertIntrinsicResult`, `unpackOperandVector`, `getNvvmMmaType`, `MmaLdMatrixOpToNVVM`, `MmaSyncOptoNVVM`, and `NVGPUMmaSparseSyncLowering`.
- MBarrier support includes `nvgpu::getMbarrierMemorySpace`, `nvgpu::getMBarrierMemrefType`, `NVGPUMBarrierCreateLowering`, and the `MBarrierBasePattern` family.
- TMA and warpgroup support includes `NVGPUTmaCreateDescriptorOpLowering`, `NVGPUTmaAsyncLoadOpLowering`, `NVGPUTmaAsyncStoreOpLowering`, `NVGPUGenerateWarpgroupDescriptorLowering`, `NVGPUWarpgroupMmaOpLowering`, and related store/init/fence/prefetch patterns.

## Control Flow
The pass installs type conversions for NVGPU token, barrier, descriptor, tensor map, and warpgroup accumulator types. It then marks LLVM, Arith, MemRef, and NVVM legal, adds SCF structural conversions, and applies partial conversion. Individual patterns calculate LLVM-compatible operands, address-space casts, descriptor bitfields, fragment unpacking/packing, or inline assembly strings before replacing NVGPU operations with NVVM or LLVM dialect operations.

## Dependencies
The file depends on GPU common conversion utilities, LLVM conversion target and pattern helpers, vector conversion utilities, Arith, GPU, LLVM, NVVM, MemRef, NVGPU, SCF transform patterns, builtin types, pattern matching, type utilities, pass support, and LLVM debug/error utilities.

## Integration Points
The conversion bridges high-level NVGPU operations into NVVM dialect operations that can later be translated to LLVM IR/PTX. It intentionally leaves MemRef legal for some generated mbarrier globals and warpgroup stores, so subsequent conversion stages must handle remaining MemRef operations. The TMA descriptor creation calls an external helper named `mgpuTensorMapEncodeTiledMemref`.

## Risks
Many lowerings encode NVIDIA-specific layout, register, and address-space assumptions. Warpgroup descriptor generation manually packs bitfields, so element size, swizzle, and pointer arithmetic changes are risky. Sparse MMA is emitted as inline assembly and depends on exact constraints and PTX syntax. Some TODOs note incomplete mode support for TMA and address space 7 handling. Type support is selective; unsupported element types reach `llvm_unreachable` in some helpers.

## Test/build signals
Tests should exercise `nvgpu.ldmatrix`, `nvgpu.mma.sync`, sparse MMA, device async copy/create/wait, each mbarrier op, TMA descriptor/load/store/fence/prefetch, warpgroup MMA and store/init, and vector reciprocal lowering. Build signals include successful linkage with NVGPU, NVVM, LLVM common conversion, GPU runtime transform, and SCF transform libraries.
