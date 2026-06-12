# Research: sources/llvm-project/mlir/lib/Reducer/Tester.cpp

## Purpose
Implements the reducer interestingness tester by verifying IR, writing it to a temporary file, and invoking an external script.

## Important APIs/data structures
`Tester::isInteresting(Operation *)` returns `(Interestingness, size)` based on verifier success, emitted file size, and script result. `Tester::isInteresting(StringRef)` runs the configured script.

## Control Flow
The operation path verifies the IR, creates a temporary `.mlir` file, prints the operation, computes byte size from the output stream, and delegates to the file path tester. The file path tester builds argument vector with the test case path, user args, and the path again, then calls `llvm::sys::ExecuteAndWait`; nonzero exit means interesting.

## Dependencies
Depends on `Tester.h`, MLIR verifier, LLVM filesystem/process utilities, and `ToolOutputFile`.

## Integration Points
Used by both `OptReductionPass` and `ReductionTreePass` to accept or reject candidate reductions.

## Risks
The script protocol is unusual: zero returns false and nonzero returns true. Temporary files are kept through `ToolOutputFile` lifetime behavior and must be emitted without stream errors.

## Test/build signals
Reducer tests need scripts that exercise true/false outcomes, verifier rejection, and error handling for failing process execution.
