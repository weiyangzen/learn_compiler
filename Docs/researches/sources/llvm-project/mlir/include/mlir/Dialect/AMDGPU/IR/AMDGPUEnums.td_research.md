# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPUEnums.td

## Purpose

This TableGen file defines AMDGPU dialect enums used by attributes, operations, assembly formats, and lowering helpers.

## Important APIs and Data Structures

Enums include `AMDGPU_AddressSpace` with fat raw buffer, buffer resource, and fat structured buffer cases; `AMDGPU_DPPPerm` with quad, row, wave, mirror, and broadcast permutations; `AMDGPU_SchedBarrierOpOpt` as a bit enum for scheduler barrier categories; `AMDGPU_MFMAPermB`; `AMDGPU_LoadTemporalHint`; and `AMDGPU_CacheScope`.

## Control Flow

TableGen emits C++ enums, symbolization helpers, parser/printer support, and enum attributes consumed by `AMDGPUAttrs.td`. Operations in `AMDGPUOps.td` use the generated enum attributes to constrain operands and assembly.

## Dependencies

The file includes `AMDGPUBase.td`, `mlir/IR/EnumAttr.td`, and `mlir/IR/Properties.td`. It depends on MLIR TableGen enum and property support.

## Integration Points

Generated enums are included by `AMDGPUEnums.h` and wrapped as dialect attributes by `AMDGPUAttrs.td`. They configure DPP, MFMA, scheduling barriers, address spaces, and prefetch behavior.

## Risks

Numeric enum values can be ABI- or hardware-encoding-sensitive. Renaming symbol strings affects textual IR compatibility. Bit enum cases for scheduler barriers must remain aligned with backend expectations.

## Test and Build Signals

Build signals include successful generation of enum include fragments. Test signals include parsing/printing all enum attributes, symbolizing enum strings, and lowering operations that rely on enum numeric encodings.
