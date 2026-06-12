# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/FunctionCallUtils.h

## Purpose

`FunctionCallUtils.h` declares helper functions that find or create LLVM dialect function declarations for common C runtime calls. It is used by lowering and debugging support that needs external print, allocation, deallocation, or memref-copy functions.

## Important APIs and Data Structures

- Print helpers include signed/unsigned integer, half/bfloat/float/double, APFloat, string, open/close/comma/newline declarations.
- Allocation helpers include `malloc`, `aligned_alloc`, `free`, generic alloc/free variants, and `memrefCopy`.
- `lookupOrCreateFn` is the generic primitive for declaring a function with parameter types, result type, vararg flag, and reserved-name flag.
- APIs return `FailureOr<LLVM::LLVMFuncOp>` and accept `OpBuilder`, module operation, and optional `SymbolTableCollection`.

## Control Flow

Callers request a named runtime function declaration in a module. The implementation looks up an existing symbol, verifies its signature if present, or inserts a new `LLVMFuncOp` declaration with the expected signature. Failures report signature mismatches or invalid module context.

## Dependencies

The header includes MLIR operation support and forward-declares `LLVMFuncOp`, builder, module, location, type, value range, and symbol table collection types. It depends on LLVM dialect function operation definitions in generated headers for the implementation.

## Integration Points

Lowering passes that emit debug printing, heap allocation, generic runtime calls, or memref copy calls use these helpers to avoid duplicating declaration logic. Runtime libraries or libc must provide the actual symbols at link/run time.

## Risks

The helpers only declare functions; missing runtime implementations still fail later. Existing declarations with incompatible signatures correctly cause failure, so callers must handle `FailureOr`. Custom string print runtime names must match `void(char const*)`.

## Test and Build Signals

Build signals include compilation of lowering code that includes this header. Test signals include creating declarations in an empty module, reusing compatible existing declarations, failing on incompatible declarations, and correct signatures for allocation and print functions across index type choices.
