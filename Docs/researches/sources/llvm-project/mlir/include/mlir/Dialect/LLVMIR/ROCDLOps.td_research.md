# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/ROCDLOps.td

## Purpose
Defines the ROCDL dialect's TableGen surface: AMDGPU LLVM intrinsic wrappers, ROCDL discardable attributes, AMDGPU target attributes, and op/attribute helper classes.

## Important APIs/data structures
- `ROCDL_Dialect` declares dialect name `rocdl`, namespace `::mlir::ROCDL`, dependency on `LLVM::LLVMDialect`, default attribute parsing, and operation attribute verification.
- Dialect helpers expose kernel and workgroup attribute names plus AMDGPU address-space constants for global, shared, constant, and private memory.
- `ROCDL_Attr`, `ROCDL_Op`, `ROCDL_IntrPure1Op`, `ROCDL_IntrOp`, and `ROCDL_ConcreteNonMemIntrOp` are reusable bases for attribute and intrinsic wrappers.
- The file declares many intrinsic families: special ID registers, barriers, raw/buffer loads and stores, LDS/global transfer ops, WMMA/SWMMAC/dot operations, packed conversion and scaling ops, math intrinsics, and prefetch/atomic operations.
- `ROCDL_TargetAttr` models AMDGPU target compilation settings including optimization level, triple, chip, features, ABI, flags, and link files.

## Control flow
TableGen control flow is declarative. Helper classes lower operation definitions to `LLVM_IntrOpBase` using `amdgcn_` intrinsic names derived from op mnemonics. Multiclasses and `foreach` patterns expand repeated conversion and matrix-instruction families. Generated builders, verifiers, parsers, printers, and LLVM builders then drive runtime behavior in compiled MLIR.

## Dependencies
Includes GPU compilation attribute interfaces, `LLVMOpBase.td`, and side-effect interfaces. It relies on MLIR TableGen backends to emit operation declarations/definitions, attribute definitions, dialect declarations, and LLVM translation hooks used by the public ROCDL header.

## Integration points
ROCDL is a GPU lowering target integrated with MLIR's LLVM dialect and GPU offloading attributes. The file's documentation points tests toward ROCDL parser/printer coverage and LLVM IR translation coverage. The target attribute is consumed by GPU compilation management to select AMDGPU code generation settings.

## Risks
Most ops are intended to be one-to-one LLVM intrinsic wrappers, so divergence from LLVM intrinsic signatures or immarg positions can create silent translation bugs. The file declares many low-level packed and matrix forms where type constraints, result vector shapes, and memory side effects must be exact. Target attribute defaults must stay synchronized with target attachment passes noted in comments.

## Test/build signals
Build signals include successful generation of `ROCDLOps*.inc` files and compilation of `ROCDLDialect.h` consumers. Tests should cover operation syntax, verifier constraints, and LLVM IR lowering for representative intrinsic families, especially memory operations, WMMA/SWMMAC/dot ops, target attributes, and discardable kernel metadata.
