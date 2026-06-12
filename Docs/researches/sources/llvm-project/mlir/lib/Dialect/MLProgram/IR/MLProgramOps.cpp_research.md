# Research: sources/llvm-project/mlir/lib/Dialect/MLProgram/IR/MLProgramOps.cpp

## Purpose
This file provides custom assembly helpers, parsing/printing for `ml_program.func`, and verifier/symbol-resolution logic for MLProgram global operations.

## Important APIs/data structures
Important helpers include `parseTokenOrdering`/`printTokenOrdering`, `parseTypedInitialValue`/`printTypedInitialValue`, and `parseSymbolVisibility`/`printSymbolVisibility`. `FuncOp::parse` and `FuncOp::print` delegate to `function_interface_impl`. `GlobalOp::verify` enforces immutable globals having an initial value. Load/store ops expose `getGlobalOp` helpers and implement `verifySymbolUses`.

## Control Flow
Custom parsing reads optional token ordering clauses, optional initial attributes with explicit types, and required symbol visibility keywords. Function parsing builds a normal MLIR `FunctionType`. Global load/store verification resolves referenced symbols through `SymbolTableCollection`, checks existence, mutability where relevant, and type equality between the referenced global and the operation operand/result.

## Dependencies
The file depends on MLProgram IR headers, MLIR builders, and function implementation interfaces. Symbol verification relies on MLIR symbol table infrastructure from generated op interfaces.

## Integration Points
The assembly helpers are referenced by TableGen op assembly formats. The verifier methods are called by MLIR verification for `global`, `global_load`, `global_load_const`, `global_load_graph`, `global_store`, and `global_store_graph`. Transform and bufferization code relies on these ops having well-typed symbol references.

## Risks
Symbol lookup behavior differs between some ops: plain load/store walk parent ops manually, while graph variants use nearest-symbol lookup from the immediate parent. Changes to allowed nesting can affect resolution. Type checks are exact, so shaped type variance or future type adaptation requires verifier updates. Mutable/immutable rules are enforced only through these verifiers.

## Test/build signals
Parser/printer tests should cover ordering clauses, typed initial values, and visibility keywords. Verifier tests should cover undefined globals, immutable global initialization, const loads from mutable globals, stores to immutable globals, and load/store type mismatches.
