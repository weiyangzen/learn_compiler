# Research: sources/llvm-project/orc-rt/include/orc-rt/SimpleSymbolTable.h

## Purpose
Declares a small string-to-pointer symbol table used by ORC-RT bootstrap and SPS C-interface registration code to publish executor-side entry points without pulling in the larger LLVM JIT symbol machinery.

## Important APIs and Data Structures
The central type is `SimpleSymbolTable`, with `SymbolMap`, `Symbol` pairs, `MutatorFn`, `add`, `addUnique`, `lookup`, `empty`, `size`, `begin`, `end`, `operator[]`, and `clear`. `makeIncompatibleDefsError` constructs diagnostics for conflicting duplicate names.

## Control Flow
Callers build temporary or permanent maps of `{name, address}` pairs. `add` overwrites or merges freely, while `addUnique` rejects conflicting definitions. Lookup accepts a vector of symbol names and returns a vector of addresses or an error if a requested symbol is absent.

## Dependencies
Depends on ORC runtime `Error`, `move_only_function`, and standard strings, views, vectors, and unordered maps. Implementations live in `lib/executor/SimpleSymbolTable.cpp`.

## Integration Points
It is used by `BootstrapInfo`, `NativeDylibManager::Create`, `SimpleNativeMemoryMap::Create`, and all `sps-ci` registration helpers. It provides the shared handoff surface between runtime services and bootstrap clients.

## Risks
Risks include accidental overwrites with `add`, mismatched symbol-name constants, storing addresses with incorrect function/object type, and relying on unordered-map iteration order. Duplicate detection matters because bootstrap tables may combine several service interfaces.

## Test and Build Signals
Build signals are successful executor library and SPSCI compilation. Runtime/test signals are bootstrap tests finding session and SPSCI symbols, NativeDylibManager and SimpleNativeMemoryMap registration tests, and SimpleSymbolTable-specific lookup/duplicate tests elsewhere in ORC-RT.
