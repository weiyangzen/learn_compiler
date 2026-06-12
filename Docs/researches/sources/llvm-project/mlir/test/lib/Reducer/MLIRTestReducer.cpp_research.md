# Research: sources/llvm-project/mlir/test/lib/Reducer/MLIRTestReducer.cpp

## Purpose
Defines the `test-mlir-reducer` pass used as an intentionally failing optimization for `mlir-reduce` tests.

## Important APIs/Data Structures
`TestReducer` is a `PassWrapper<TestReducer, OperationPass<>>`; it overrides `getArgument`, `getDescription`, and `runOnOperation`, and is registered by `registerTestReducer`.
Local definitions observed: `TestReducer`.

## Control Flow
The pass walks every operation below the current root, checks `OperationName` strings for `op_crash`, prints a reducer failure message to `llvm::errs`, and terminates the process with exit code 1.

## Dependencies
Uses only MLIR pass infrastructure plus core operation walking and LLVM error output.
Includes/imports observed: `mlir/Pass/Pass.h`.

## Integration Points
Linked into MLIR test tooling so reducer scripts can invoke `mlir-opt -test-mlir-reducer` as an interestingness oracle.

## Risks
It exits the process directly rather than signaling pass failure; this is deliberate for reducer testing but unsuitable for normal pass composition.

## Test/Build Signals
Expected to be exercised by `mlir-reduce` tests and scripts that search stderr for the generated failure string.

Source length: 50 lines.
