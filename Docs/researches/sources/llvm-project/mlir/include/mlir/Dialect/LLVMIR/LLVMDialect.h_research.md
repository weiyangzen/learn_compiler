# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMDialect.h

## Purpose

`LLVMDialect.h` is the main public C++ header for the MLIR LLVM dialect. It exposes generated LLVM operations, intrinsic operations, the dialect class, GEP helper types, global string creation, LLVM-module checks, and index conversion helpers.

## Important APIs and Data Structures

- `GEPConstantIndex` and `GEPArg` represent constant or dynamic indices for `llvm.getelementptr`.
- `GEPIndicesAdaptor<DynamicRange>` iterates over encoded constant indices and dynamic index values.
- Generated op classes come from `LLVMOps.h.inc` and `LLVMIntrinsicOps.h.inc`.
- Generated dialect declarations come from `LLVMOpsDialect.h.inc`.
- Utility functions include `createGlobalString`, `satisfiesLLVMModule`, and `parentLLVMModule`.
- `convertArrayToIndices` converts integer attribute arrays to vectors.

## Control Flow

Generated op classes and dialect declarations are expanded first, then helper templates and functions are declared. `GEPIndicesAdaptor` walks `rawConstantIndices`; when an entry equals the dynamic sentinel, it consumes the next dynamic value, otherwise it returns an integer attribute for the constant index.

## Dependencies

The header includes bytecode, LLVM attributes, interfaces, types, builtin ops, dialect and op support, call/control-flow/function/type/side-effect/view interfaces, thread-local cache support, and LLVM pointer-union utilities.

## Integration Points

Nearly all LLVM dialect clients include this header. GEP builders and folders use `GEPArg` and `GEPIndicesAdaptor`; conversion passes use LLVM module checks and global string creation; generated intrinsic ops support import/export of LLVM intrinsics.

## Risks

GEP constant index encoding is constrained to a 29-bit embedded integer, so builders must respect that limit and dynamic sentinel semantics. `GEPIndicesAdaptor::operator[]` is linear, so callers should iterate when scanning all indices. Module checks must remain aligned with LLVM dialect requirements for globals and functions.

## Test and Build Signals

Build signals include successful generated op and dialect inclusion. Test signals include GEP parsing/building/folding with mixed constant and dynamic indices, global string creation in valid modules, module validation, and conversion of array attributes to index vectors.
