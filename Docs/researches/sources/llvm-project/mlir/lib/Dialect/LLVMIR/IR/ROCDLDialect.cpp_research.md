# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/ROCDLDialect.cpp

## Purpose
This file implements MLIR's ROCDL dialect registration and custom assembly handling for several AMDGCN raw buffer operations. ROCDL is presented as GPU-specific additions on top of the LLVM dialect, with unknown operations permitted because not every ROCDL intrinsic is modeled as a registered MLIR operation.

## Important APIs/data structures
The main APIs are `ROCDLDialect::initialize`, `ROCDLDialect::verifyOperationAttribute`, `ROCDLTargetAttr::verify`, and custom `parse`/`print` methods for raw buffer load/store/atomic operations. The raw buffer parsers enforce operand counts and types such as `vector<4xi32>` resource descriptors and `i32` offset operands. `ROCDLInlinerInterface` makes ROCDL operations legal to inline. `ROCDLTargetAttr` carries target compilation metadata including optimization level, target triple, chip, feature string, ABI version, flags, and link files.

## Control Flow
Initialization registers generated operations and attributes, allows unknown operations, adds the inliner interface, and promises `gpu::TargetAttrInterface` for `ROCDLTargetAttr`. Each custom parser reads operands and a trailing type, then resolves operands against the expected ROCDL intrinsic signature. Attribute verification rejects the ROCDL kernel attribute on non-`LLVM::LLVMFuncOp` operations. Target attribute verification checks opt level range, non-empty triple/chip, accepted ABI versions `400`, `500`, or `600`, and string-only link file arrays.

## Dependencies
The file depends on generated ROCDL dialect, operation, and attribute include files, the GPU compilation interfaces, the LLVM dialect, core MLIR parsing/printing support, and LLVM ADT utilities. It directly integrates with `LLVM::LLVMFuncOp` for kernel attribute validation and with `gpu::TargetAttrInterface` through a promised interface.

## Integration Points
This is the runtime registration point for ROCDL operations and attributes used by AMD GPU lowering and target serialization. The promised target interface lets GPU compilation code recognize ROCDL target attributes once the corresponding interface implementation is linked. Custom assembly forms here affect textual IR compatibility for AMDGCN raw buffer intrinsic operations.

## Risks
The dialect intentionally allows unknown operations, which improves forward compatibility but can hide misspelled or unsupported ROCDL operations until later translation. The raw buffer parsers duplicate similar operand-resolution logic, so a signature change must be applied consistently. ABI validation is string-based and narrowly accepts three versions; new ABI versions require code changes. The target file array check validates only string type, not path existence.

## Test/build signals
Build coverage comes through the ROCDL dialect library and generated `.inc` files. Useful tests are parser/printer round trips for raw buffer ops, verifier tests for the kernel attribute on valid and invalid operations, and target attribute verifier tests for opt level, empty triple/chip, ABI version, and non-string link entries.
