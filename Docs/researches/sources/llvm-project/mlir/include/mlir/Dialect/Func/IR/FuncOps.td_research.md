# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/IR/FuncOps.td

## Purpose
Defines the core MLIR Func dialect and its function/call/return operations.

## Important APIs/Data Structures
Definitions include `Func_Dialect`, `Func_Op`, `CallOp`, `CallIndirectOp`, `ConstantOp`, `FuncOp`, and `ReturnOp`. They use interfaces and traits such as `CallOpInterface`, `SymbolUserOpInterface`, `FunctionOpInterface`, `OpAsmOpInterface`, `IsolatedFromAbove`, `ReturnLike`, and `Terminator`.

## Control Flow
TableGen generates operation classes, builders, custom method hooks, parser/printer formats, verifiers, folders, canonicalizers, and docs. Runtime semantics center on symbol-referenced direct calls, SSA-valued indirect calls, symbol constants, isolated function regions, and return terminators matching function signatures.

## Dependencies
Depends on enum attrs, op assembly and symbol interfaces, call/control-flow/function/infer-type/side-effect interfaces.

## Integration Points
Integrated by `FuncOps.h`, MLIR symbol infrastructure, inliner, call graph analysis, dialect conversion, and nearly every pass handling function-like IR.

## Risks
Function signature consistency, symbol resolution, argument/result attributes, and region isolation are critical. Changes can affect large parts of MLIR and downstream dialects.

## Test/Build Signals
Build signals are generated Func op/dialect includes. Tests should cover direct/indirect calls, symbol constants, function parsing, external declarations, return verification, cloning, and call-interface behavior.
