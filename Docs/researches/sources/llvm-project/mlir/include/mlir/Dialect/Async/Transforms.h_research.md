# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/Transforms.h

## Purpose
Declares helper APIs for async transformations, especially lowering parallel loops to async tasks.

## Important APIs/Data Structures
`AsyncMinTaskSizeComputationFunction` customizes task granularity, and `populateAsyncParallelForPatterns` populates rewrite patterns with minimum task size, maximum task count, and optional size computation callback.

## Control Flow
A pass creates a `RewritePatternSet`, calls the population helper with scheduling parameters, then applies patterns to rewrite eligible parallel loops into async execution constructs.

## Dependencies
It depends on MLIR rewrite patterns, values, and integer configuration. Implementation depends on scf/async operation definitions.

## Integration Points
Used by the `async-parallel-for` pass and custom pipelines that want the same rewrite behavior without using the full pass.

## Risks
Granularity parameters affect both correctness of bounds splitting and runtime performance. Custom min-task callbacks must produce valid SSA values in the right insertion context.

## Test/Build Signals
Compilation of async transforms and tests for `async-parallel-for` pattern results, task count limits, and minimum task sizes validate the API.
