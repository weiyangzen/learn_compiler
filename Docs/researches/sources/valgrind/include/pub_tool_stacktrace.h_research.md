# Research: sources/valgrind/include/pub_tool_stacktrace.h

## Purpose

`pub_tool_stacktrace.h` declares short-lived stack trace capture, traversal, and printing APIs for tools.

## Important APIs and Data Structures

`StackTrace` is an `Addr*` array of code addresses. `VG_(get_StackTrace)` unwinds a thread into instruction-pointer, stack-pointer, and frame-pointer arrays. `VG_(get_StackTrace_with_deltas)` additionally adjusts the first stack pointer. `VG_(apply_StackTrace)` applies a callback with index, `DiEpoch`, address, and opaque pointer. `VG_(pp_StackTrace)` prints a trace, and `VG_(get_and_pp_StackTrace)` captures and prints in one step.

## Control Flow

Callers allocate arrays, call a capture function with a maximum frame count, and consume only entries before the returned count. Frame zero is the thread's current IP; later frames point to the last byte of call instructions. Traversal and printing respect `--show-below-main`.

## Dependencies

It includes `pub_tool_basics.h` for `Addr`, `DiEpoch`, `ThreadId`, and primitive types. It depends on stack unwinding, thread state, and debug-info symbolization for printing.

## Integration Points

Short-lived stack traces complement long-lived `ExeContext` records. Tools use them for immediate diagnostics, debugging output, and analyses that do not need canonicalized error-context storage.

## Risks

Entries from `ips[return_value]` onward are undefined. The precise meaning of returned addresses differs between frame zero and callers. Incorrect deltas can skew unwinding. Long-lived storage should use `ExeContext` rather than raw stack trace arrays.

## Test and Build Signals

Signals include stack capture depth tests, SP/FP output tests, first IP/SP delta tests, below-main filtering, printing with and without debug info, and architecture-specific unwinding coverage.
