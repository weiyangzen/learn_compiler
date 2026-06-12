# Research: sources/llvm-project/mlir/include/mlir/IR/SymbolInterfaces.td

## Purpose
Defines TableGen interfaces and traits for MLIR operations and attributes that define or reference symbols. It is the declarative source for generated `SymbolOpInterface`, `SymbolUserOpInterface`, `SymbolUserAttrInterface`, and the native `SymbolTable` trait plumbing used by symbol-aware IR.

## Important APIs and Data Structures
`SymbolOpInterface` exposes `getNameAttr`, `setName`, visibility predicates and mutators, symbol-use queries, replacement, optional-symbol behavior, declaration status, and discardability. `SymbolUserOpInterface` and `SymbolUserAttrInterface` provide `verifySymbolUses` hooks. The `SymbolTable` native op trait marks operations whose region directly contains uniquely named symbols.

## Control Flow
The generated symbol verifier first handles optional symbols, then delegates structural checks to `detail::verifySymbol`, rejects public declarations, rejects symbol operations with results, and checks that registered parents have the symbol table trait. Default interface methods route most behavior through `mlir::SymbolTable`.

## Dependencies
This file includes `mlir/IR/OpBase.td` and assumes C++ support from `SymbolTable`, `StringAttr`, `Operation`, `LogicalResult`, and generated interface infrastructure.

## Integration Points
Dialect ODS definitions attach these interfaces to symbol-defining ops, symbol users, and attributes that carry symbol references. The generated declarations are included by `SymbolTable.h`, tying TableGen contracts to runtime symbol lookup and verification.

## Risks
Optional symbols depend on the exact presence of `sym_name`; an op that overrides name accessors inconsistently can evade expected class checks. Public declarations are rejected, and symbols with results are invalid, so dialect authors must align operation shape with these invariants.

## Test and Build Signals
Build coverage comes from TableGen generation of `SymbolInterfaces.h.inc` and `SymbolInterfacesAttrInterface.h.inc`. Useful tests are dialect verifier tests for symbol visibility, duplicate names, optional symbols with missing `sym_name`, symbol-use verification failures, and rename/replace behavior.
