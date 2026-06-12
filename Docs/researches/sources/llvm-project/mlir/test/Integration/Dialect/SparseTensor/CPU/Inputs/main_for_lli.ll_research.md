# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/CPU/Inputs/main_for_lli.ll

## Purpose
This LLVM IR helper provides an `i32 @entry_lli()` wrapper around a void `@entry()` function for SparseTensor CPU integration tests executed with `lli`.

## Important APIs/Data Structures
The file declares `void @entry()` and defines `i32 @entry_lli()` that calls `@entry` and returns `0`.

## Control Flow
When linked or concatenated into an LLVM IR test, `lli` can execute `entry_lli` as a non-void entry point. The wrapper calls the real void entry function and converts successful completion into integer zero.

## Dependencies
It depends on external IR providing the `@entry` definition and on test RUN lines selecting `entry_lli` or using it as an executable entry shim.

## Integration Points
SparseTensor CPU tests use this file to adapt MLIR-generated void entry functions to `lli`'s execution constraints.

## Risks
If the generated entry function name changes or if tests stop using void `@entry`, this shim may become stale. It does not propagate errors from `@entry` because the callee returns void.

## Test/Build Signals
The helper succeeds when `lli` can resolve `@entry`, call it, and receive return code `0` from `entry_lli`.
