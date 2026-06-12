# Research: sources/llvm-project/mlir/lib/Dialect/Func/Utils/Utils.cpp

## Purpose
This file implements reusable Func dialect utilities for remapping function signatures and call sites, deduplicating function arguments based on call operands, and looking up or creating function declarations.

## Important APIs/data structures
Key public APIs are `func::replaceFuncWithNewMapping`, `func::replaceCallOpWithNewMapping`, `func::deduplicateArgsOfFuncOp`, `func::lookupFnDecl`, `func::createFnDecl`, and `func::lookupOrCreateFnDecl`. Local helpers are `getInverseMapping` and templated `getMappedElements`.

## Control flow
`getInverseMapping` converts old-index-to-new-index arrays into new-index-to-old-index groups. `replaceFuncWithNewMapping` requires a one-block function, computes new input/result types and attrs from inverse mappings, creates a replacement function with the same name/visibility, maps old arguments to new arguments, clones the old body, rewrites the return operands to representative old results, and erases the old function. `replaceCallOpWithNewMapping` computes new operands/result types from mappings, creates a replacement call, remaps old result uses to new results, preserves `no_inline`, and erases the old call. `deduplicateArgsOfFuncOp` supports exactly one call to the function, creates a mapping that merges duplicate call operands while preserving first-use order, then applies function and call replacement. Declaration helpers lookup symbols with optional `SymbolTableCollection`, verify exact function type matches, insert private declarations at the start of the symbol table, and provide a lookup-or-create wrapper with a default i64 result type.

## Dependencies
The file depends on Func ops/util headers, IR mapping, pattern rewriting, LLVM ADT helpers, and LLVM debug logging.

## Integration points
Func transform dialect ops call these utilities for signature permutation and argument deduplication. Other conversions can use declaration helpers to ensure runtime/helper functions exist in a symbol table.

## Risks
`replaceFuncWithNewMapping` only supports single-block functions and assumes grouped old indices mapping to the same new index have identical types/attributes. Deduplication currently fails when the function has zero or more than one call op. Declaration lookup treats type mismatch as failure with a diagnostic, so callers must distinguish not found from mismatched found declarations.

## Test/build signals
The file builds into `MLIRFuncUtils`. Tests should cover signature permutation, duplicate argument removal, result remapping, `no_inline` preservation on calls, one-call restriction failures, declaration lookup type mismatch, and insertion with/without `SymbolTableCollection`.
