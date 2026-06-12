# Research: sources/llvm-project/mlir/lib/Dialect/IRDL/IRDLSymbols.cpp

## Purpose
Provides IRDL-specific symbol lookup helpers that resolve symbols relative to the enclosing `irdl.dialect` definition.

## Important APIs/data structures
Defines local `lookupDialectOp` and public overloads of `mlir::irdl::lookupSymbolNearDialect` for `SymbolTableCollection` and direct `SymbolTable` lookup.

## Control Flow
`lookupDialectOp` walks parent operations until it finds a `DialectOp`, then lookup starts from that dialect op's parent symbol table. If no dialect op is found, the code treats it as unreachable misuse.

## Dependencies
Depends on IRDL dialect operation definitions and MLIR symbol table utilities through the included header.

## Integration Points
Used by IRDL verifiers and verifier construction to resolve type and attribute definitions inside the nearest IRDL dialect scope.

## Risks
The helper assumes all callers originate inside an IRDL dialect definition. Calling it elsewhere triggers `llvm_unreachable`, so public callers must maintain that precondition.

## Test/build signals
Tests should cover symbol resolution inside nested IRDL dialect definitions and failure diagnostics in higher-level verifiers for missing symbols.
