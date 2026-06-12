# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/IR/FunctionCallUtils.cpp

## Purpose
`FunctionCallUtils.cpp` centralizes helpers that look up or declare common external C/runtime functions in an LLVM dialect symbol table. It supports printing/debugging runtime hooks and allocation/copy routines used by lowerings into the LLVM dialect.

## Important APIs/data structures
- `lookupOrCreateFn()` is the generic API for finding or inserting an `LLVM::LLVMFuncOp` with a specific `LLVMFunctionType`.
- `lookupOrCreateReservedFn()` wraps the generic helper for fixed-signature runtime names whose redefinition with a different type is prohibited.
- Print helpers include `lookupOrCreatePrintI64Fn`, `lookupOrCreatePrintU64Fn`, `lookupOrCreatePrintF16Fn`, `lookupOrCreatePrintBF16Fn`, `lookupOrCreatePrintF32Fn`, `lookupOrCreatePrintF64Fn`, `lookupOrCreateApFloatPrintFn`, `lookupOrCreatePrintStringFn`, `lookupOrCreatePrintOpenFn`, `lookupOrCreatePrintCloseFn`, `lookupOrCreatePrintCommaFn`, and `lookupOrCreatePrintNewlineFn`.
- Allocation helpers include `lookupOrCreateMallocFn`, `lookupOrCreateAlignedAllocFn`, `lookupOrCreateFreeFn`, `lookupOrCreateGenericAllocFn`, `lookupOrCreateGenericAlignedAllocFn`, and `lookupOrCreateGenericFreeFn`.
- `lookupOrCreateMemRefCopyFn()` declares the `memrefCopy` runtime entry point.

## Control Flow
Callers provide an `OpBuilder`, a symbol-table operation, desired function name, parameter types, result type, and optional `SymbolTableCollection`. `lookupOrCreateFn()` first searches for an existing `LLVMFuncOp`. If one exists, it verifies the exact function type and returns it. If a non-LLVM symbol with the same name exists, it returns failure so callers can retry after conversion rather than creating a duplicate symbol.

When no conflicting symbol exists, the helper temporarily moves the builder insertion point to the start of the module-like operation's first block, creates an external `LLVMFuncOp`, and optionally inserts it into the cached `SymbolTableCollection`.

The specialized helpers are thin type constructors around this generic path, using MLIR integer/float types and opaque `LLVMPointerType` for `char *` and `void *` runtime arguments.

## Dependencies
- Depends on `FunctionCallUtils.h` for declarations and `LLVMDialect.h` for `LLVMFuncOp`, `LLVMFunctionType`, `LLVMVoidType`, and `LLVMPointerType`.
- Uses MLIR `OpBuilder`, `Operation`, `SymbolTable`, and `SymbolTableCollection`.
- Assumes the provided container operation has the `SymbolTable` trait and a non-empty region.

## Integration Points
- Used by conversion patterns and lowering utilities that need runtime function declarations without duplicating declaration logic.
- Integrates with both uncached `SymbolTable::lookupSymbolIn` and cached `SymbolTableCollection` lookup/insert flows.
- The helper names correspond to runtime/library functions that must be provided externally by libc or an MLIR support runtime.

## Risks
- Signature mismatch for a reserved runtime function is a hard failure and emits an error on the existing function.
- Returning failure for same-name non-LLVM symbols is intentional but requires callers to handle retry/deferred conversion.
- The file assumes opaque pointer modeling where char and void pointers share `LLVM::LLVMPointerType::get(context)`.
- Runtime availability is outside this file; successful declaration does not guarantee link-time availability.

## Test/build signals
- Build coverage comes from users including `FunctionCallUtils.h` and linking the LLVM dialect IR library.
- Unit or conversion tests should check declaration insertion order, exact function signatures, cached symbol table insertion, mismatch diagnostics, and non-LLVM symbol conflicts.
- End-to-end runtime tests should verify that generated calls link against the intended support functions.
