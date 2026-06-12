# Research: sources/llvm-project/mlir/include/mlir/Target/SMTLIB/Namespace.h

## Purpose
Provides a simple namespace utility for generating unique names within an IR scope, especially for SMT-LIB export naming.

## Important APIs/Data Structures
`Namespace` stores a `StringMap<size_t>` of next suffix indices and a lock flag. APIs add names from `ModuleOp`, `SymbolCache`, or strings; erase before locking; clear; and generate `newName(name)` or `newName(name, suffix)`.

## Control Flow
Clients prepopulate the namespace with existing symbols, then request new names. The first collision-free original is returned when possible; otherwise `_N` or `_N_suffix` variants are generated. After name generation, erase is forbidden to preserve consistency.

## Dependencies
Depends on builtin ops, `SymbolTable`, `SymCache`, LLVM `SmallString`, `StringSet/StringMap`, and `Twine`.

## Integration Points
Integrated with SMT-LIB symbol emission and other target emitters needing deterministic unique names outside full `SymbolTable` support.

## Risks
The class is not thread-safe and returns `StringRef`s into the internal map, so namespace lifetime must outlive uses. Locking prevents removal after generation but callers must respect it.

## Test/Build Signals
Signals include unit tests for collision handling, suffix handling, erase-before-lock behavior, module/symbol-cache population, and deterministic output ordering where required.
