# Research: sources/llvm-project/mlir/lib/IR/SymbolTable.cpp

## Purpose
`SymbolTable.cpp` implements MLIR symbol table construction, lookup, insertion, renaming, visibility handling, verification, symbol-use walking, use replacement, cached/locked symbol table collections, symbol-user maps, visibility parsing, and generated symbol interfaces.

## Important APIs/data structures
- `SymbolTable` maps `StringAttr` names to symbol operations inside one single-block `OpTrait::SymbolTable` operation.
- Symbol metadata helpers include `getSymbolName`, `setSymbolName`, `getSymbolVisibility`, `setSymbolVisibility`, `getNearestSymbolTable`, `lookupSymbolIn`, and `lookupNearestSymbolFrom`.
- Verification helpers are `detail::verifySymbolTable` and `detail::verifySymbol`.
- `SymbolScope` models a symbol reference representation plus the operation or region scope in which uses may appear.
- Use APIs include `getSymbolUses`, `symbolKnownUseEmpty`, and `replaceAllSymbolUses` overloads for symbols by name or operation and limits by operation or region.
- `SymbolTableCollection` caches symbol tables without locking; `LockedSymbolTableCollection` wraps cached lookup with reader/writer locking.
- `SymbolUserMap` maps symbol operations to operations that reference them.

## Control Flow
Construction asserts the parent has one single-block symbol-table region and records direct child operations that have a string symbol name, silently ignoring duplicates so verification can diagnose them later. Insertion places unattached symbols into the table body before a terminator if present, then uniquifies names on collision. Renaming first rewrites all symbol uses within the table operation, then removes the old map entry, changes the name attribute, and reinserts the symbol.

Lookup of nested `SymbolRefAttr` resolves the root in the current table, then walks nested references through nested symbol-table operations; private nested symbols stop resolution. Symbol-use walking traverses attributes pre-order but skips nested symbol refs and does not enter nested symbol-table scopes. Potentially unknown symbol tables, defined as unregistered/dialectless single-region operations, cause conservative failure for use walking. Use replacement computes valid references for the symbol in each visible scope, then uses `AttrTypeReplacer` to rewrite exact and prefix `SymbolRefAttr` matches without descending into nested symbol refs.

## Dependencies
The file depends on symbol table headers, builders, op implementation, LLVM set vectors, small strings, string switches, and optional support. It uses MLIR operations, regions, symbol traits/interfaces, symbol ref attributes, attr replacement, walking, and generated includes `SymbolInterfaces.cpp.inc` and `SymbolInterfacesAttrInterface.cpp.inc`.

## Integration Points
Modules and dialect operations with `OpTrait::SymbolTable` use this implementation for symbol lookup and verification. `SymbolUserOpInterface` and `SymbolUserAttrInterface` verification is invoked from symbol-table verification. Passes that clone, rename, inline, or delete symbol operations use these APIs to preserve symbolic references. Locked collections support concurrent lookup scenarios.

## Risks
Unknown single-region operations stop use discovery to avoid crossing possible symbol-table scopes; callers must handle `std::nullopt` or failure. Rename assumes all uses can be rewritten before mutating the map. Duplicate symbols are tolerated by the constructor but invalid after verification. Visibility affects nested lookup and all-use visibility reasoning. Prefix replacement of nested symbol references is subtle and can corrupt references if scope collection is wrong.

## Test/build signals
Signals include parser/verifier tests for duplicate names and invalid visibility, nested symbol lookup with private/nested/public visibility, renaming with nested `SymbolRefAttr` prefixes, unknown symbol-table conservatism, `SymbolUserOpInterface` and attribute-interface verification, cached collection invalidation, and locked lookup under parallel access. Build signals include generated symbol interface compilation.
