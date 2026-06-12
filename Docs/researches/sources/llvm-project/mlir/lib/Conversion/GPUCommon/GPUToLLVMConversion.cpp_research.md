# Research: sources/llvm-project/mlir/lib/Conversion/GPUCommon/GPUToLLVMConversion.cpp

## Purpose
This file implements host-side GPU dialect lowering to LLVM dialect and a slim `mgpu*` runtime ABI. It converts GPU memory management, launches, waits, async tokens, host registration, default device selection, and sparse GPU operations into LLVM calls and legalized `gpu.launch_func` operations.

## Important APIs/data structures
The pass is `GpuToLLVMConversionPass`. The reusable pattern entry point is `mlir::populateGpuToLLVMConversionPatterns`. The main base class is `ConvertOpToGpuRuntimeCallPattern`, which carries LLVM primitive types, `FunctionCallBuilder` declarations for runtime shims, and a `getNumElements` helper.

Important runtime builders include stream/event calls (`mgpuStreamCreate`, `mgpuEventRecord`, etc.), memory calls (`mgpuMemAlloc`, `mgpuMemcpy`, `mgpuMemset16/32`), launch operand legalization, and sparse library calls for dense/sparse descriptors, SpMV, SpMM, SDDMM, SpGEMM, CSR pointer updates, and cuSPARSELt 2:4 paths.

## Control flow
The pass first greedily lowers vector transfer/from-elements shapes that need preprocessing. It configures `LowerToLLVMOptions`, discovers all loaded dialects implementing `ConvertToLLVMPatternInterface`, keeps GPU modules and binaries legal, marks `gpu.launch_func` dynamically legal when operands are converted, adds vector/memref/async/GPU runtime patterns, and runs partial conversion.

Individual operation patterns validate that converted operands are LLVM-compatible and, for async GPU ops, require exactly one dependency when the op produces an async token. Allocation computes memref descriptor sizes, calls `mgpuMemAlloc`, and returns a descriptor plus stream for async cases. Deallocation, memcpy, and memset extract descriptor pointers and call runtime functions. Wait and async-yield patterns translate token lifetimes between streams and events. Launch legalization promotes kernel operands, optionally intersperses static memref byte sizes, merges multiple async dependencies onto one stream, and recreates `gpu.launch_func` with LLVM operands.

Sparse patterns are mostly direct adapters: they extract memref allocated pointers, convert MLIR element/index types to cuSPARSE enum integers, call the relevant `mgpu*` function, and replace the original op with handles, sizes, and/or propagated stream tokens.

## Dependencies
The file depends on Arith, Async, ControlFlow, Func, GPU, LLVM, MemRef, Vector conversion utilities, ConvertToLLVM interfaces, greedy rewriting, dialect conversion, and GPU runtime pass declarations. Sparse conversions depend on GPU dialect sparse handle types and operation definitions.

## Integration points
The `FunctionCallBuilder::create` helper inserts external `llvm.func` declarations in the enclosing module. The file also attaches `GPUModuleOpConvertToLLVMInterface`, which exposes conversion attributes from a single GPU module target attribute to the generic ConvertToLLVM machinery.

## Risks
The async conversion assumes converted streams/events are not reused after waits because the lowering destroys them. Non-async launch with async dependencies is rejected to avoid unsafe destruction. Host-shared allocations cannot be async. Memcpy/memset require identity-layout memrefs and only 16- or 32-bit memset values. Sparse lowering contains hard-coded enum mappings and cuSPARSELt descriptor sizes, so backend/runtime ABI drift is risky. The 2:4 sparsity detection depends on defining ops and can hit unreachable paths for unexpected producers.

## Test/build signals
Tests should cover stream/event creation and destruction, async-yield event recording, wait versus wait async, allocation host-shared and device paths, memcpy/memset pointer/address-space handling, launch operand promotion with bare-pointer and interspersed-size conventions, dynamic legality of `gpu.launch_func`, host register/unregister, default device calls, and all sparse descriptor/operation rewrites including cuSPARSELt 2:4 branches.
