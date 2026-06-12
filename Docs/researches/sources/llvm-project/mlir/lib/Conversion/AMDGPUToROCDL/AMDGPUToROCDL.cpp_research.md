# Research: sources/llvm-project/mlir/lib/Conversion/AMDGPUToROCDL/AMDGPUToROCDL.cpp

## Purpose

This file implements the MLIR conversion from the AMDGPU dialect to the ROCDL and LLVM dialects. It is the main lowering bridge for AMD-specific GPU operations: raw buffer accesses, barriers, waits, MFMA/WMMA/dot matrix instructions, packed fp8/fp6/fp4 conversions, LDS/global transpose loads, global-to-LDS copies, DPP/permlane lane movement, gfx1250 tensor data mover descriptors, and AMDGPU-specific type/address-space conversions.

## Important APIs/data structures

- `ConvertAMDGPUToROCDLPass` parses the pass `chipset` option, builds an `LLVMTypeConverter`, registers patterns, marks `amdgpu::AMDGPUDialect` illegal, and applies partial conversion to LLVM/ROCDL.
- `populateAMDGPUToROCDLConversionPatterns` is the public pattern population entry point for this file. It registers all op lowerings and type conversions needed by external pipelines.
- `populateCommonGPUTypeAndAttributeConversions` maps generic GPU memory spaces and `gpu::NamedBarrierType` into ROCDL/LLVM address spaces and pointer types.
- `populateAMDGPUTypeAndAttributeConversions` maps AMDGPU address spaces, `DsBarrierStateType`, `TDMBaseType`, `TDMGatherBaseType`, and one-to-many `TDMDescriptorType`.
- `Chipset` constants and helpers such as `hasDot*Insts`, `typeIsExpectedBf8ForChipset`, and `typeIsExpectedFp8ForChipset` gate architecture-specific intrinsics.
- Buffer helpers `getLinearIndexI32`, `getNumRecords`, and `makeBufferRsrc` compute descriptor offsets, byte bounds, and ROCDL buffer resource handles.
- Matrix intrinsic selectors `mfmaOpToIntrinsic`, `mfmaOpToScaledIntrinsic`, `wmmaOpToIntrinsic`, `sparseWMMAOpToIntrinsic`, `smfmacOpToIntrinsic`, and `dotOpToIntrinsic` encode the supported shape/type/chipset matrix.
- TDM helpers `AMDGPUMakeDmaBaseLowering`, `AMDGPULowerDescriptor`, and `AMDGPUTensorLoadStoreOpLowering` assemble gfx1250 descriptor vectors and lower tensor mover ops.

## Control Flow

The pass starts by parsing the chipset string; invalid names emit an error and signal pass failure. It then constructs a conversion target where AMDGPU is illegal and LLVM/ROCDL are legal, populates patterns, and runs `applyPartialConversion`.

Most lowering classes follow the same flow: validate chipset and operand/type shape, convert MLIR types through `LLVMTypeConverter`, pack operands into backend intrinsic ABI form, create an ROCDL or LLVM operation, and replace or erase the AMDGPU op. Raw buffer lowerings build buffer resources from memref descriptors, linearize indices, scale offsets by element byte width, normalize sub-32-bit vector loads/stores, and dispatch to raw pointer buffer intrinsics. Wait/barrier lowerings choose between legacy packed `s_waitcnt`, gfx12 split wait instructions, ROCDL barriers, inline asm for older local barriers, and LLVM fences with MMRA attributes.

Matrix lowering is selector-driven. MFMA, scaled MFMA, sparse MFMA, WMMA, scaled WMMA, sparse WMMA, and dot operations map operation attributes and element types to concrete ROCDL intrinsic operation names. The lowering then bitcasts bf16/sub-byte/fp8/fp6/fp4 operands as required, attaches attributes such as `cbsz`, `abid`, `blgp`, `opsel`, scale formats, signs, reuse, and clamp, and replaces the source op with the intrinsic result.

The later conversion families handle memory movement and utility operations. Transpose loads choose LDS or global transpose load intrinsics by element width and chipset. Gather/global-async-to-LDS operations compute source and destination element pointers and select width-specific copy intrinsics. Packed conversion lowerings convert between packed fp8/fp6/fp4/bf8/fp32/fp16/bf16 encodings using chipset-specific ROCDL conversion ops. DPP, swizzle, and permlane lowerings decompose values to i32 chunks, apply lane movement intrinsics, and recompose. Gfx1250 LDS barrier state and TDM descriptor lowerings construct packed i32/i64 state or descriptor vectors with explicit bit placement.

## Dependencies

The file depends on AMDGPU dialect IR/enums/utilities, GPU common conversion support, LLVM common conversion infrastructure, memref descriptor helpers, LLVM and ROCDL dialects, MLIR pattern/pass infrastructure, and LLVM AMDGPU support utilities. It uses `DataLayout`, `MemRefDescriptor`, `LLVMTypeConverter`, `LLVMConversionTarget`, ROCDL generated intrinsic op classes, and LLVM dialect operations heavily.

## Integration Points

This conversion is consumed by MLIR GPU-to-ROCDL lowering pipelines and by any pass pipeline that calls `populateAMDGPUToROCDLConversionPatterns`. It integrates with generated pass registration through `GEN_PASS_DEF_CONVERTAMDGPUTOROCDLPASS`, with GPU memory-space conversion shared by other GPU lowering code, and with downstream LLVM AMDGPU intrinsics via ROCDL operation names. The type materialization for `TDMDescriptorType` uses `UnrealizedConversionCastOp` so one-to-many descriptor conversion can compose with dialect conversion.

## Risks

- Chipset gates are central and fragile; a wrong predicate can generate an intrinsic unsupported by the target or reject a valid one.
- Many intrinsic ABI encodings depend on exact bit packing, operand bitcasts, vector widths, and attribute names. Small changes can silently miscompile matrix or packed-float operations.
- Several TODOs mention missing runtime validation for descriptor preconditions such as power-of-two pad interval, size bounds, alignment, and iteration count ranges.
- Raw buffer bounds and `numRecords` handling differ for gfx1250 and for bounds-checking mode; incorrect handling affects memory safety or performance.
- Some code assumes verifier-enforced shapes via `assert`; malformed IR or verifier drift can become crashes in optimized builds.

## Test/build signals

The build target is `MLIRAMDGPUToROCDL` from the sibling CMake file. Useful validation signals are successful compilation of generated ROCDL intrinsic references, `mlir-opt` conversion tests for each AMDGPU op family, architecture-specific tests for gfx908/gfx90a/gfx942/gfx950/gfx1200/gfx1250, and negative tests for unsupported chipset/type/shape combinations. Because this file contains many ABI encodings, FileCheck tests should inspect emitted ROCDL op names, operand bitcasts, attributes, wait/barrier forms, descriptor vectors, and error diagnostics.
