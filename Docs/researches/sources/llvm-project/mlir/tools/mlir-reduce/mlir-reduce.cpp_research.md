# Research: sources/llvm-project/mlir/tools/mlir-reduce/mlir-reduce.cpp

## Purpose
This file is the executable entry point for the MLIR reducer. It registers passes and dialects, creates an MLIR context, and delegates reduction behavior to `mlirReduceMain`.

## Important APIs/data structures
- `registerAllPasses` registers production passes.
- `DialectRegistry` plus `registerAllDialects` populate parsing support.
- Optional `test::registerTestDialect` adds test dialect parsing in test builds.
- `MLIRContext` owns the registry for the reducer.

## Control flow
`main` registers all passes, builds and fills a dialect registry, optionally registers the test dialect, constructs a context, and calls `mlirReduceMain(argc, argv, context)`.

## Dependencies
It depends on MLIR dialect/pass initialization, IR context, and the reducer main library. Test builds depend on the test dialect function.

## Integration points
This wrapper connects command-line reduction workflows to `MLIRReduceLib` with a fully populated context.

## Risks
Any dialect absent from the registry may make candidate inputs fail to parse, limiting reducer usefulness. Pass registration must happen before reducer code attempts pass-based transformations.

## Test/build signals
Runtime success or failure is returned from `mlirReduceMain`. Build success in test mode confirms the optional test dialect linkage.
