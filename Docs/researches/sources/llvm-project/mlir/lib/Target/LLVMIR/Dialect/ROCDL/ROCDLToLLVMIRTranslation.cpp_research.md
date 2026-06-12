# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/ROCDL/ROCDLToLLVMIRTranslation.cpp

## Purpose

This file implements LLVM IR export support for the ROCDL dialect. It converts ROCDL operations through generated intrinsic conversion code and amends exported LLVM functions or instructions with AMDGPU-specific calling conventions, function attributes, and metadata.

## Important APIs/data structures

- `ROCDLDialectLLVMIRTranslationInterface` implements `LLVMTranslationDialectInterface`.
- `convertOperation` includes `mlir/Dialect/LLVMIR/ROCDLConversions.inc`, which supplies operation-to-intrinsic conversion cases.
- `amendOperation` interprets ROCDL dialect attributes on `llvm.func` operations and generated LLVM instructions.
- It uses `llvm::CallingConv::AMDGPU_KERNEL`, LLVM function attributes such as `amdgpu-flat-work-group-size`, `amdgpu-waves-per-eu`, `uniform-work-group-size`, and LLVM metadata nodes such as `amdgpu.last.use`.

## Control Flow

Operation conversion binds `Operation &opInst = *op`, includes the generated conversion table, and returns failure if no generated case handles the operation. Attribute amendment checks each supported ROCDL attribute name against helpers from the ROCDL dialect. Kernel attributes set AMDGPU kernel calling convention and default workgroup/uniform-workgroup attributes. Other function-level attributes validate the owning op is an `LLVMFuncOp`, validate attribute value types, and then set corresponding LLVM function attributes or metadata. Instruction-level memory metadata is attached by iterating over the LLVM instructions emitted for the source operation.

## Dependencies

The file depends on `ROCDLDialect.h`, `ModuleTranslation`, builtin attributes, LLVM IR builder/intrinsics headers, and the generated `ROCDLConversions.inc`. It assumes the ROCDL dialect attribute helpers define stable names and value contracts for kernel markers and AMDGPU tuning metadata.

## Integration Points

`registerROCDLDialectTranslation` inserts `ROCDL::ROCDLDialect` into a registry and attaches the translation interface. During module export, `ModuleTranslation` dispatches ROCDL operations to this interface and calls `amendOperation` for dialect attributes on functions or operations. The emitted LLVM IR is intended for AMDGPU/ROCm backends.

## Risks

Many amendment branches require the annotated operation to be `llvm.func`; misuse reports operation errors. Attribute values are type-checked at export time, so malformed IR blocks translation. Kernel lowering sets default flat workgroup size and uniform-work-group-size unless already present, which affects backend assumptions. The legacy max-flat-work-group-size branch overlaps with the string-valued flat-work-group-size branch and must stay consistent until clients migrate.

## Test/build signals

Build requires generated ROCDL conversion includes. Tests should check operation intrinsic emission, kernel calling convention, default and overridden workgroup-size attributes, waves-per-EU, uniform-work-group-size true/false behavior, unsafe FP atomics, required workgroup metadata, and instruction metadata for last-use/no-remote/no-fine-grained/ignore-denormal attributes.
