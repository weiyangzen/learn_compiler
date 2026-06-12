# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/IR/AMDGPUEnums.h

## Purpose

`AMDGPUEnums.h` includes generated AMDGPU enum declarations and provides a helper for encoding global prefetch options as LLVM immediate values.

## Important APIs and Data Structures

The key API is `amdgpu::getGlobalPrefetchLLVMEncoding(LoadTemporalHint hint, Scope scope, bool isSpeculative)`. It uses generated enums `LoadTemporalHint` and `Scope` from `AMDGPUEnums.h.inc`.

## Control Flow

The helper starts with the temporal hint value, adjusts the low bit for non-speculative `RT` and `HT` variants, then combines cache scope in upper bits by shifting scope left by three and OR-ing it with the hint encoding.

## Dependencies

The header includes generated enum definitions, builtin attribute interfaces, op implementation support, and LLVM STL helpers. It depends on enum values declared in `AMDGPUEnums.td`.

## Integration Points

The helper is used by lowering paths for `amdgpu.global_prefetch` to encode temporal hint, cache scope, and speculation into the immediate form expected by LLVM/ROCDL intrinsics.

## Risks

Bit encoding is hardware/LLVM-intrinsic sensitive. Adding enum values or changing numeric assignments in `AMDGPUEnums.td` must preserve this helper's assumptions about low temporal bits and upper scope bits.

## Test and Build Signals

Build signals include generated enum include availability. Test signals include global prefetch lowering producing expected immediate encodings for RT/HT speculative and non-speculative modes and all cache scopes.
