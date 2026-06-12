# Research: sources/llvm-project/mlir/include/mlir/Interfaces/CallInterfaces.h

## Purpose
Declares handwritten support utilities for MLIR call/callable interfaces and includes generated interface declarations.

## Important APIs and Data Structures
`CallInterfaceCallable` is a `PointerUnion<SymbolRefAttr, Value>` representing a callee. `call_interface_impl` declares callable resolution, function signature parsing/printing, function result-list parsing, and argument/result attribute population helpers.

## Control Flow
Resolution helpers optionally use a cached `SymbolTableCollection` to avoid repeated linear scans. Parsing helpers follow documented function-signature grammars. Printing emits signatures with optional body-region SSA arguments and optional empty result lists.

## Dependencies
Includes `OpImplementation.h`, `SymbolTable.h`, and LLVM `PointerUnion`. Includes generated `CallInterfaces.h.inc`.

## Integration Points
Used by `CallOpInterface`, `CallableOpInterface`, function-like operation parsers/printers, call verification, and transformations that resolve or rewrite callees.

## Risks
Callable resolution depends on symbol table correctness and may return null. Parser/printer callers must keep argument/result attribute arrays aligned with type counts.

## Test and Build Signals
Tests should cover direct and indirect calls, cached symbol resolution, signature parse/print round-trips, external callables, and arg/result attribute storage.
