# Research: sources/llvm-project/mlir/include/mlir/IR/SymbolTable.h

## Purpose
Declares MLIR's runtime symbol table API for operations with `OpTrait::SymbolTable`, plus utilities for lookup, uniquing, renaming, use discovery, replacement, lazy symbol-table collections, and symbol-user indexing.

## Important APIs and Data Structures
`SymbolTable` owns an operation-backed `DenseMap<Attribute, Operation *>`, supports `lookup`, `insert`, `remove`, `erase`, `rename`, and `renameToUnique`, and defines `Visibility` as `Public`, `Private`, or `Nested`. `SymbolUse` and `UseRange` represent symbol references. `SymbolTableCollection` lazily caches tables; `LockedSymbolTableCollection` wraps lookup with an RW mutex; `SymbolUserMap` maps symbols to user operations.

## Control Flow
Construction scans symbols inside a symbol-table operation. Insert may rename to avoid collisions and inserts the operation into the table body. Rename updates the table and all visible symbol uses. Static lookup APIs resolve flat or nested `SymbolRefAttr`s in explicit or nearest symbol tables. Use collection refuses to cross nested symbol tables and returns `std::nullopt` when unknown operations make conservative analysis impossible.

## Dependencies
Depends on MLIR attributes and operation definitions, `llvm::DenseMap`, `SetVector`, `StringMap`, and `SmartRWMutex`. The generated symbol interfaces are included at the end of the header.

## Integration Points
Used by symbol-defining dialects, parsers/printers for `sym_name` and `sym_visibility`, `CallInterfaces`, symbol verification, and transformations that rename, erase, or replace symbol references.

## Risks
Cached `SymbolTableCollection` entries must be invalidated after erasing and recreating symbol-table operations. `LockedSymbolTableCollection` only protects lazy table construction, not arbitrary mutation of individual symbol tables. Use replacement can fail if unknown nested symbol-table-like operations are present.

## Test and Build Signals
Compile signals include the generated `SymbolInterfaces*.inc` includes. Behavioral tests should exercise nested lookup, visibility, insertion uniquing, collection invalidation, threaded lookup through `LockedSymbolTableCollection`, and failure paths for unresolved nested references.
