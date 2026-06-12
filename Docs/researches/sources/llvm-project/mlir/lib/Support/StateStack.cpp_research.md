# Research: sources/llvm-project/mlir/lib/Support/StateStack.cpp

## Purpose
Provides the out-of-line anchor for the `StateStackFrame` class.

## Important APIs/data structures
Defines `void StateStackFrame::anchor() {}`.

## Control Flow
There is no runtime logic beyond forcing a vtable/key-function location or otherwise anchoring the class implementation.

## Dependencies
Depends on `mlir/Support/StateStack.h`.

## Integration Points
Supports the state stack abstraction declared in the header.

## Risks
Minimal; removing the anchor may change linkage/vtable emission behavior.

## Test/build signals
Successful linkage of users of `StateStackFrame` is the relevant signal.
