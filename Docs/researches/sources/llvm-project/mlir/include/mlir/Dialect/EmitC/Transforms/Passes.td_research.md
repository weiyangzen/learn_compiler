# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/Transforms/Passes.td

## Purpose
Defines the TableGen metadata for EmitC transformation passes.

## Important APIs/Data Structures
Passes are `FormExpressionsPass`, which wraps C-operator ops in `emitc.expression` and folds single-use expressions, and `WrapFuncInClassPass`, which converts `emitc.func` into `emitc.class` with function arguments becoming fields. `WrapFuncInClassPass` has a `func-name` string option defaulting to `operator()`.

## Control Flow
TableGen emits pass constructors, options, registration, C API, and docs. At runtime, generated option plumbing drives implementation patterns from `Transforms.h`.

## Dependencies
Depends on `mlir/Pass/PassBase.td` and declares `emitc::EmitCDialect` as a dependent dialect.

## Integration Points
Used by `Passes.h` and the EmitC transforms CMake generation target.

## Risks
Expression formation can change evaluation order if side-effect interfaces are wrong. Wrapping functions into classes must preserve argument attributes, symbol names, field access, and body terminators.

## Test/Build Signals
Build signals are generated pass declarations/docs. Tests should cover pass pipeline parsing, `func-name` option behavior, expression folding, and class-wrapping examples.
