# Research: sources/llvm-project/mlir/lib/Conversion/XeVMToLLVM/XeVMToLLVM.cpp

## Purpose
Implements the XeVM-to-LLVM conversion pass and pattern population. It lowers XeVM operations to LLVM dialect calls targeting Intel OpenCL/SPIR-V builtins, rewrites selected LLVM operations that carry XeVM cache-control attributes, and performs a post-conversion vector-extract cleanup for SPIR-V legality.

## Important APIs/data structures
Key entry points are `populateXeVMToLLVMConversionPatterns` and `ConvertXeVMToLLVMPass::runOnOperation`. Conversion helpers include `mangle`, `getTypeMangling`, `createDeviceFunctionCall`, cache-control metadata builders, and pattern classes such as `MMAToOCLPattern`, `LoadStorePrefetchToOCLPattern`, `BlockLoadStore1DToOCLPattern`, `LLVMLoadStoreToOCLPattern`, `TruncfToOCLPattern`, `MMAMxToOCLPattern`, and `AllocaToGlobalPattern`. `LLVMFuncAttributeOptions` centralizes convergent, nounwind, willreturn, and memory-effect attributes for generated LLVM functions.

## Control Flow
The pass builds a `ConversionTarget`, marks XeVM illegal, marks LLVM dynamically legal except addrspace-3 allocas and `cache_control` operations, then applies partial conversion. Pattern rewrites create or look up LLVM function symbols, synthesize OpenCL-compatible argument lists, apply pointer annotations for cache control, and replace or erase XeVM ops. After conversion, a greedy pass applies `HandleVectorExtractPattern` with folding disabled to hoist or merge contiguous `llvm.shufflevector` slices and reduce illegal large-vector use.

## Dependencies
Depends on MLIR conversion infrastructure, LLVM dialect, XeVM dialect, GPU module support, function-call utilities, greedy rewrite driver, and LLVM support utilities. It also relies on generated conversion pass declarations from `mlir/Conversion/Passes.h.inc`.

## Integration Points
The populated patterns are consumed by the generated `ConvertXeVMToLLVMPass`. Generated calls use `LLVM::lookupOrCreateFn`, SPIR_FUNC calling convention, LLVM memory-effect attributes, and module-level LLVM globals for metadata strings. It also touches LLVM load/store ops directly when they retain XeVM `cache_control` attributes.

## Risks
The mangling and builtin naming logic must match Intel OpenCL builtin ABI exactly. Cache-control annotation creates module globals and chained `llvm.intr.ptr.annotation` ops, so insertion-point and symbol-table assumptions matter. Several conversions have narrow type and shape support; unsupported cases fail conversion. The vector-extract cleanup rewrites LLVM IR structurally and could be sensitive to vector size, mask, and address-space assumptions.

## Test/build signals
Build coverage comes from the XeVM conversion library and generated pass headers. Useful test signals are MLIR conversion tests that check emitted LLVM calls, cache-control metadata annotations, addrspace-3 alloca rewriting, unsupported match failures, and post-conversion vector shuffle rewrites.
