# Research: sources/llvm-project/mlir/lib/Conversion/TensorToSPIRV/TensorToSPIRV.cpp

## Purpose
This file implements Tensor dialect rewrite patterns for SPIR-V lowering, currently focused on converting `tensor.extract` from small static constant tensors into SPIR-V local-variable access and load operations.

## Important APIs/data structures
`TensorExtractPattern` derives from `OpConversionPattern<tensor::ExtractOp>`. It stores a `byteCountThreshold`, computes row-major strides, creates a function-scope `spirv::VariableOp`, initializes it with `spirv::StoreOp`, linearizes indices with `spirv::linearizeIndex`, creates `spirv::AccessChainOp`, and replaces the extract with `spirv::LoadOp`. Public API: `populateTensorToSPIRVPatterns`.

## Control Flow
The pattern validates scalar element type, static shape, and total byte size under the threshold. It only supports tensors that have already become `spirv::ConstantOp`. It allocates a local SPIR-V variable, stores the constant tensor, linearizes the extraction indices, accesses the element through an access chain, and loads the element.

## Dependencies
Dependencies include Tensor, SPIR-V ops, SPIR-V conversion/type converter, SPIR-V layout utilities, and affine map utilities.

## Integration Points
`TensorToSPIRVPass.cpp` registers this pattern alongside Arith and Func SPIR-V conversions. It helps lower constant tensor element reads inside SPIR-V-compatible code.

## Risks
Dynamic shapes, non-scalar element types, tensors exceeding the byte threshold, and non-constant tensor values fail. The 64-byte threshold used by the pass is conservative and may reject otherwise valid extractions.

## Test/build signals
Tests should cover successful small constant extraction, rank/stride linearization, threshold rejection, dynamic shape rejection, non-scalar element rejection, and non-constant tensor failure.
