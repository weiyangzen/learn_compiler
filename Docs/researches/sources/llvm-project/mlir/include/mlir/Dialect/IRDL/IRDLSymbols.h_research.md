# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IRDLSymbols.h

## Purpose

`IRDLSymbols.h` declares helper functions for resolving IRDL symbols relative to the enclosing `irdl.dialect` definition. It centralizes the dialect-local symbol lookup semantics needed by IRDL constraints.

## Important APIs and Data Structures

- `lookupSymbolNearDialect(SymbolTableCollection &, Operation *source, SymbolRefAttr symbol)` resolves a symbol using an existing symbol table collection.
- `lookupSymbolNearDialect(Operation *source, SymbolRefAttr symbol)` provides the same lookup without an explicit collection.
- The API operates on `Operation *` and `SymbolRefAttr`, returning the resolved `Operation *` or null.

## Control Flow

The lookup starts from a source operation nested under an IRDL dialect definition, finds the symbol table associated with that dialect definition, and resolves the provided symbol reference there. The overload accepting `SymbolTableCollection` enables cached lookup across repeated resolutions.

## Dependencies

The header includes `mlir/IR/Operation.h` and `mlir/IR/SymbolTable.h`. It depends on IRDL's convention that operation, type, and attribute definitions are symbols nested inside `irdl.dialect`.

## Integration Points

`irdl.base` and `irdl.parametric` use symbol references to type or attribute definitions. Verifiers and loaders can call these helpers so dialect-absolute IRDL references resolve consistently without duplicating symbol-table traversal logic.

## Risks

The source operation must be nested inside an IRDL dialect definition. Calling this helper from the wrong context can produce null lookup or incorrect diagnostics. Symbol references must remain aligned with IRDL's dialect-local naming model, especially for cross-definition references like `@dialect::@type`.

## Test and Build Signals

Build signals include clean inclusion with MLIR symbol table APIs. Test signals include successful local and dialect-qualified symbol lookup, failure on missing or wrong-kind symbols, and repeated lookup behavior with `SymbolTableCollection` caching.
