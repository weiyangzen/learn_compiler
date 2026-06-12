# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPUAttrs.td

## Purpose

This TableGen file defines AMDGPU dialect enum attributes, including address-space and hardware-option attributes used by AMDGPU operations.

## Important APIs and Data Structures

Defined attributes include `AMDGPU_AddressSpaceAttr`, `AMDGPU_DPPPermAttr`, `AMDGPU_SchedBarrierOpOptAttr`, `AMDGPU_MFMAPermBAttr`, `AMDGPU_LoadTemporalHintAttr`, and `AMDGPU_CacheScopeAttr`. They wrap enums from `AMDGPUEnums.td` in dialect attributes with names such as `address_space`, `dpp_perm`, and `load_temporal_hint`.

## Control Flow

TableGen consumes these enum-attribute definitions to generate parser/printer, storage, and C++ accessors. Operations in `AMDGPUOps.td` reference these attributes in their argument lists and assembly formats.

## Dependencies

The file includes `AMDGPUBase.td` and `AMDGPUEnums.td`. It depends on MLIR enum attribute TableGen support through the enum definitions.

## Integration Points

These attributes are registered by the AMDGPU dialect and included by `AMDGPUDialect.h` through generated `AMDGPUAttrs.h.inc` fragments. They are used by operations such as DPP, scheduling barrier, MFMA, and global prefetch.

## Risks

Enum attribute assembly formats are part of textual IR compatibility. Address-space attributes encode AMDGPU-specific memory-space semantics that affect lowering to LLVM/ROCDL address spaces.

## Test and Build Signals

Build signals include successful generation of `AMDGPUAttrs.h.inc`. Test signals include parsing/printing attributes like `#amdgpu.address_space<fat_raw_buffer>` and using enum attributes in AMDGPU operation assembly.
