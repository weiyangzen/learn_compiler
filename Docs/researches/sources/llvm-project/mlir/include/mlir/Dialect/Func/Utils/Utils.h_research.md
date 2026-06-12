# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Utils/Utils.h

## Purpose
Declares utility functions for rewriting Func operations and managing runtime function declarations.

## Important APIs/Data Structures
Important APIs are `replaceFuncWithNewMapping`, `replaceCallOpWithNewMapping`, `deduplicateArgsOfFuncOp`, `lookupFnDecl`, `createFnDecl`, and `lookupOrCreateFnDecl`. They operate on `RewriterBase`, `FuncOp`, `CallOp`, `ModuleOp`, `SymbolOpInterface`, `FunctionType`, `SymbolTableCollection`, and argument/result index maps.

## Control Flow
Utilities rewrite function/call signatures according to complete old-to-new mappings, deduplicate duplicate call operands for a function with a single call, and look up or insert function declarations into symbol tables.

## Dependencies
Includes pattern matching, LLVM ArrayRef, and string support; relies on forward declarations for Func ops and module/symbol types.

## Integration Points
Used by Func transform ops, conversion/lowering code that needs runtime declarations, and signature-rewriting passes.

## Risks
Mapping arrays are asserted to cover all arguments/results, so callers must validate before calling. Symbol insertion must coordinate with `SymbolTableCollection` to avoid stale caches.

## Test/Build Signals
Build signals are utility implementation compilation. Tests should cover signature replacement, call rewriting, duplicate-argument removal, declaration lookup mismatch, and create-or-reuse behavior.
