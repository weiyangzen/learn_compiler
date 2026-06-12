# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/TransformOps/FuncTransformOps.td

## Purpose
Defines Transform dialect operations for applying Func conversions and manipulating function signatures/calls.

## Important APIs/Data Structures
Ops include `ApplyFuncToLLVMConversionPatternsOp`, `CastAndCallOp`, `ReplaceFuncSignatureOp`, and `DeduplicateFuncArgsOp`. They use transform interfaces, memory effects, conversion pattern descriptor interfaces, graph-region traits, handle/value handle types, symbol refs, and interchange arrays.

## Control Flow
TableGen generates op classes, assembly formats, verifiers, and interface declarations. Runtime transform flow collects conversion patterns, materializes casts and calls around handled values, reorders function arguments/results, or deduplicates function arguments and their call sites.

## Dependencies
Depends on Transform dialect definitions, transform interfaces/types, side-effect interfaces, region kind interface, and op base support.

## Integration Points
Integrated by Func transform extension implementations and utility functions in `Func/Utils/Utils.h`.

## Risks
Transform failures must distinguish silenceable user errors from definite implementation failures. Signature rewrites can invalidate call sites if `adjust_func_calls` handling is incomplete.

## Test/Build Signals
Build signals are generated `FuncTransformOps.*.inc`. Tests should cover parser/verifier behavior, LLVM conversion pattern collection, cast materialization, signature interchange, call adjustment, and argument deduplication.
