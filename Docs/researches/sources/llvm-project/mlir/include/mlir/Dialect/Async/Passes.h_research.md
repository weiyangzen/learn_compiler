# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/Passes.h

## Purpose
Declares Async pass constructors/registration and exposes conversion pattern population for async functions to runtime IR.

## Important APIs/Data Structures
Generated declarations are included with `GEN_PASS_DECL`; `populateAsyncFuncToAsyncRuntimeConversionPatterns(RewritePatternSet &, ConversionTarget &)` is manually declared; `GEN_PASS_REGISTRATION` emits registration code.

## Control Flow
Clients register all async passes or directly populate conversion patterns when building custom conversion pipelines.

## Dependencies
It depends on MLIR pass infrastructure, conversion targets, rewrite pattern sets, and generated pass declarations from `Passes.td`.

## Integration Points
Included by async transform libraries, MLIR tools, and downstream pipelines that lower async dialect IR.

## Risks
The manual pattern population API must stay compatible with the pass implementation. Generated pass declarations must be rebuilt when `Passes.td` changes.

## Test/Build Signals
Compilation, pass registration visibility in MLIR tools, and conversion tests for async function lowering validate it.
