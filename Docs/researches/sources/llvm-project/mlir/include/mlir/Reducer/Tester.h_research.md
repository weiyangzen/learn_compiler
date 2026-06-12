# Research: sources/llvm-project/mlir/include/mlir/Reducer/Tester.h

## Purpose
This header declares `Tester`, the mlir-reduce component that runs an external interestingness test against generated IR variants.

## Important APIs/Data Structures
`Tester::Interestingness` has `True`, `False`, and `Untested`. Constructors capture a test script and argument array. `isInteresting(Operation *topOp)` serializes or materializes an operation for testing and returns interestingness plus size. `isInteresting(StringRef testCase)` checks a file path directly. Setters update the test script and arguments.

## Control Flow
Reducer passes configure a tester from pass options. For each variant, the pass calls `isInteresting(topOp)`, and the returned pair drives `ReductionNode::update` and traversal decisions. File-based checks run the configured external program with provided arguments.

## Dependencies
It depends on built-in operations, LLVM small strings, error handling, filesystem utilities, and program execution support.

## Integration Points
`ReductionNode` stores tester results, pass options in `Passes.td` configure scripts and arguments, and tester-aware dialect reduction patterns can query interestingness while selecting transformations.

## Risks
`StringRef` and `ArrayRef<std::string>` members are non-owning, so caller-provided storage must outlive the tester. External process failures, temporary file handling, and platform differences can affect results. The tester contract must define how exit codes map to interestingness.

## Test/Build Signals
Tests should use small scripts that return success/failure, verify argument forwarding, handle missing scripts, check operation-to-file serialization, and confirm returned size changes with reduced modules.
