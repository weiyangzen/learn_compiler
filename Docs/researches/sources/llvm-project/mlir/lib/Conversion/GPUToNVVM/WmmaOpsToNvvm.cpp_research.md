# Research: sources/llvm-project/mlir/lib/Conversion/GPUToNVVM/WmmaOpsToNvvm.cpp

## Purpose
This file lowers GPU subgroup MMA/WMMA operations to NVVM dialect operations. It bridges `gpu::MMAMatrixType` and `gpu.subgroup_mma_*` ops to NVIDIA WMMA intrinsics represented by `NVVM::WMMALoadOp`, `NVVM::WMMAStoreOp`, and `NVVM::WMMAMmaOp`.

## Important APIs/data structures
Key patterns are `WmmaLoadOpToNVVMLowering`, `WmmaStoreOpToNVVMLowering`, `WmmaMmaOpToNVVMLowering`, `WmmaConstantOpToNVVMLowering`, and `WmmaElementwiseOpToNVVMLowering`. Helper APIs include `convertMMAToLLVMType`, `populateGpuWMMAToNVVMConversionPatterns`, `getElementType`, `convertOperand`, `areAllLLVMTypes`, and LLVM/NVVM extract/insert/value ops. `gpu::MMAMatrixType` supplies operand role, element type, and shape; NVVM enums encode fragment role, layout, and element type.

## Control Flow
Each conversion pattern validates that adaptor operands have already been converted to LLVM-compatible types, computes matrix dimensions/layout/type, checks for a supported NVVM intrinsic ID, and replaces the GPU op. Load/store patterns calculate a strided element pointer and lead dimension. MMA compute unpacks LLVM structs into intrinsic operands and validates matching input element types. Constants and elementwise ops build or update LLVM structs element-by-element, with scalar handling for special f64 fragment cases.

## Dependencies
The file depends on GPU dialect IR, LLVM and NVVM dialects, LLVM common conversion patterns, and memref pointer helpers inherited from `ConvertOpToLLVMPattern`.

## Integration Points
`convertMMAToLLVMType` is used as the MMA type conversion hook for NVVM lowering. `populateGpuWMMAToNVVMConversionPatterns` registers all WMMA patterns into a caller-provided `RewritePatternSet`.

## Risks
Unsupported shape/layout/type combinations fail by intrinsic-ID lookup. The lowering assumes prior type conversion and identity/normalized memref layout behavior for `getStridedElementPtr`. Elementwise support is limited to selected floating-point operations.

## Test/build signals
Build coverage comes through the GPU-to-NVVM conversion library. Useful tests should exercise WMMA load/store/compute variants, f64 scalar fragments, unsupported variant diagnostics, and elementwise constant/struct construction.
