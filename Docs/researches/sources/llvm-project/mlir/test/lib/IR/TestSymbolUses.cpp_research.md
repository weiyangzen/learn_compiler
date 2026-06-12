# Research: sources/llvm-project/mlir/test/lib/IR/TestSymbolUses.cpp

## Purpose
This file tests MLIR symbol use discovery, known-empty use checks, symbol erasure, and replacement of symbol references.

## Important APIs/Data Structures
- `SymbolUsesPass` is registered as `test-symbol-uses`.
- `SymbolReplacementPass` is registered as `test-symbol-rauw`.
- APIs include `SymbolOpInterface`, `SymbolTable::getSymbolUses`, `symbolKnownUseEmpty`, `lookupNearestSymbolFrom`, `SymbolTable::erase`, `SymbolTableCollection`, and `SymbolUserMap::replaceAllUsesWith`.

## Control Flow
The uses pass walks nested symbols, checks conservative failure cases, emits remarks about nested references and uses, records unused external top-level functions, and erases those functions through a `SymbolTable`. The replacement pass builds a `SymbolUserMap`, finds operations with `sym.new_name`, replaces all uses, and renames the symbol.

## Dependencies
The file depends on generated/local `TestOps.h`, builtin ops, symbol table utilities, and pass infrastructure.

## Integration Points
`registerSymbolTestPasses()` exposes both passes for symbol-table lit tests, including nested symbol table behavior and symbol reference rewriting.

## Risks
Unknown nested symbol tables can interrupt use collection. Erasure is intentionally limited to external functions directly under the outer module. Replacement is skipped if symbol uses cannot be collected for the module body.

## Test/Build Signals
Expected signals are remarks for found uses, no-use symbols, erased function names, failed resolutions if present, and renamed symbol references after RAUW.
