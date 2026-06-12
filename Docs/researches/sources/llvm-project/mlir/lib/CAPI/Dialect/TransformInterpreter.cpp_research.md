# Research: sources/llvm-project/mlir/lib/CAPI/Dialect/TransformInterpreter.cpp

## Purpose
This file exposes transform interpreter utilities through the C API: create/configure/destroy `TransformOptions`, apply a named transform sequence to payload IR, and merge symbols from a cloned operation into a target operation.

## Important APIs/data structures
Important APIs are `mlirTransformOptionsCreate`, `mlirTransformOptionsEnableExpensiveChecks`, `mlirTransformOptionsGetExpensiveChecksEnabled`, `mlirTransformOptionsEnforceSingleTopLevelTransformOp`, `mlirTransformOptionsGetEnforceSingleTopLevelTransformOp`, `mlirTransformOptionsDestroy`, `mlirTransformApplyNamedSequence`, `mlirMergeSymbolsIntoFromClone`. Data structures include `transform::TransformOptions`, `MlirTransformOptions`, `MlirLogicalResult`, `TransformOpInterface`, and `SymbolTableCollection`. The file bridges C callbacks/opaque handles to transform interpreter utility functions.

## Control Flow
`mlirTransformOptionsCreate` heap-allocates options and returns an opaque handle; setter/getter functions mutate/query the wrapped options; destroy deletes it. `mlirTransformApplyNamedSequence` unwraps payload root, transform root, target sequence name, and options, calls `applyNamedSequence`, and wraps success/failure. `mlirMergeSymbolsIntoFromClone` calls `mergeSymbolsInto` with unwrapped target/source operations.

## Dependencies
Direct dependencies include `mlir-c/Dialect/Transform/Interpreter.h`, C support/IR wrappers, transform IR utilities, transform interfaces, and transform interpreter utils.

## Integration Points
This file is built as `MLIRCAPITransformDialectTransforms`, separate from the main transform dialect C API. It lets C clients run transform scripts/programs after constructing or parsing transform IR.

## Risks
Options are heap-owned and must be destroyed exactly once. Applying named sequences depends on valid transform IR, payload IR, and target symbol names. Diagnostics and failure information are collapsed to `MlirLogicalResult`, so callers may need separate diagnostic capture for details.

## Test/build signals
Build should link with `MLIRTransformDialectTransforms`. Tests should create options, toggle both boolean settings, apply a known named sequence successfully and with an expected failure, and verify symbol merging behavior on cloned operations.

