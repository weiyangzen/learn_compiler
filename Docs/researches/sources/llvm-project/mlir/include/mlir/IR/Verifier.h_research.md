# Research: sources/llvm-project/mlir/include/mlir/IR/Verifier.h

## Purpose
Declares the top-level MLIR IR verifier entry point for operations and optionally their nested operations.

## Important APIs and Data Structures
The single public API is `LogicalResult verify(Operation *op, bool verifyRecursively = true)`. It reports errors through the operation's `MLIRContext` and returns failure on invariant violations.

## Control Flow
When invoked recursively, the verifier checks the operation and nested operations. When `verifyRecursively` is false, callers assert that nested operations have already been verified and only the current operation's relevant checks should run.

## Dependencies
Depends on `mlir/Support/LLVM.h` for `LogicalResult` and forward declares `Operation`.

## Integration Points
Used after parsing, IR construction, pass transformations, and tests to catch invalid IR. Operation traits and interfaces contribute specific verification hooks that the verifier implementation invokes.

## Risks
Disabling recursive verification can hide nested invalid IR if callers' assumptions are wrong. Verification may be expensive, so pass pipelines must balance debug coverage and runtime cost.

## Test and Build Signals
Tests should cover success, failure diagnostics, recursive versus non-recursive behavior, and interaction with operation trait/interface verifiers. Build signal is successful linkage to the verifier implementation.
