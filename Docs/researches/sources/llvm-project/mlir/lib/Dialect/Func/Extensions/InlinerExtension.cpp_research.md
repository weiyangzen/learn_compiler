# Research: sources/llvm-project/mlir/lib/Dialect/Func/Extensions/InlinerExtension.cpp

## Purpose
This file registers a `DialectInlinerInterface` for the Func dialect, defining how `func.call`, `func.func`, and `func.return` participate in MLIR inlining.

## Important APIs/data structures
`FuncInlinerInterface` derives from `DialectInlinerInterface`. It implements legality hooks for calls/regions and two `handleTerminator` overloads for inlined `func.return`. Public registration is `mlir::func::registerInlinerExtension`.

## Control flow
Inlining legality rejects calls marked `no_inline` and callable functions marked `no_inline`; all other operations and regions are legal to inline. When a returned block must branch to a continuation, `handleTerminator(Operation *, Block *)` replaces `func.return` with `cf.br` forwarding return operands. When inlining directly replaces result values, `handleTerminator(Operation *, ValueRange)` replaces each result use with the corresponding return operand.

## Dependencies
The file depends on ControlFlow ops for `cf.br`, Func ops, dialect interfaces, and inlining utilities.

## Integration points
`registerInlinerExtension` adds the interface to `FuncDialect` through a registry extension and loads `cf::ControlFlowDialect` because terminator handling may create `cf.br`.

## Risks
The legality hook only checks `no_inline` attributes on direct `func.call` and `func.func`; custom callable ops require their own interfaces. Terminator replacement assumes `func.return` operands match continuation/result values.

## Test/build signals
The file builds into `MLIRFuncInlinerExtension`. Inliner tests should cover normal inlining, `no_inline` on calls and functions, return-to-branch rewriting, and direct result replacement.
