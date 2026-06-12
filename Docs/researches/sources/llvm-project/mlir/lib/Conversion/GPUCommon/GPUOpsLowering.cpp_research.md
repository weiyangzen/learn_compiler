# Research: sources/llvm-project/mlir/lib/Conversion/GPUCommon/GPUOpsLowering.cpp

## Purpose
This file implements shared GPU-to-LLVM lowering utilities for GPU functions, returns, dynamic shared memory, printf variants, vector scalarization, string globals, external declarations, and GPU memory-space attribute conversion.

## Important APIs/data structures
Reusable exported helpers are `getOrDefineFunction`, `getOrCreateStringConstant`, `populateGpuMemorySpaceAttributeConversions`, and the pattern implementations declared in `GPUOpsLowering.h`. Key classes are `GPUFuncOpLowering`, `GPUDynamicSharedMemoryOpLowering`, `GPUPrintfOpToHIPLowering`, `GPUPrintfOpToLLVMCallLowering`, `GPUPrintfOpToVPrintfLowering`, and `GPUReturnOpLowering`.

`GPUFuncOpLowering` consumes `GPUFuncOpLoweringOptions` to select alloca/workgroup address spaces, kernel metadata names, calling conventions, and whether workgroup attributions are encoded as extra function arguments. It uses `LoweredLLVMFuncAttrs`, `LLVMTypeConverter`, `MemRefDescriptor`, and `TypeConverter::SignatureConversion`.

## Control flow
GPU function lowering optionally inserts pointer arguments for workgroup attributions, otherwise creates internal workgroup globals. It converts the GPU function signature, builds LLVM function attributes and calling convention metadata, constructs descriptors for workgroup and private attributions, moves the region into an `llvm.func`, converts region types, propagates selected argument attributes to converted LLVM arguments, and erases the original `gpu.func`.

Dynamic shared memory lowering finds or creates a zero-sized LLVM global in the GPU module address space, takes its address, emits a GEP to the first element, builds a zero-sized memref descriptor, and replaces `gpu.dynamic.shared.memory`.

Printf lowering has three routes: HIP hostcall sequence using `__ockl_printf_*`, direct external `printf` call with configurable address space/calling convention/name, and `vprintf` with promoted arguments packed into an alloca struct. Return lowering converts `gpu.return` to `llvm.return`, including bare-pointer memref extraction and multiple-result struct packing.

## Dependencies
The file depends on GPU, LLVM, LLVMCommon conversion patterns, vector conversion helpers, symbol tables, format utilities, and function attribute lowering. It is target-neutral but parameterized by NVVM/SPIR-V-specific options supplied by callers.

## Integration points
`GPUToNVVM` and `GPUToLLVMSPV` both reuse `GPUFuncOpLowering`, `GPUReturnOpLowering`, printf lowerings, and dynamic shared memory lowering. Host runtime conversion uses `getOrDefineFunction`/`getOrCreateStringConstant` style helpers for declarations and global strings. Memory-space conversion plugs into type converters via a caller-provided `MemorySpaceMapping`.

## Risks
Workgroup attribution lowering assumes static memref shapes. Private attribution lowering drops memory space by design for NVVM-style allocas. Attribute propagation only copies a selected set of LLVM argument attributes and warns when `noalias` cannot be copied through non-bare pointer expansion. Dynamic shared memory alignment is derived from bits divided by element bit width and must stay consistent with target expectations. Printf ABI details differ sharply between HIP, generic LLVM, SPIR-V, and vprintf paths.

## Test/build signals
Tests should cover kernel/non-kernel function attributes, workgroup attribution as globals and as arguments, private attribution allocas, argument attribute propagation, dynamic shared memory global reuse and address space, bare-pointer and descriptor `gpu.return`, vector scalarization, HIP printf grouping/promotion, configurable printf naming/calling convention, and vprintf struct packing.
