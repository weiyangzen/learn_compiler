# Research: sources/valgrind/include/pub_tool_libcassert.h

## Purpose

`pub_tool_libcassert.h` defines assertion, panic, exit, and scheduler-status utilities for tool code. It is the public tool-facing assertion layer over Valgrind's core failure reporting.

## Important APIs and Data Structures

`tl_assert` and `tl_assert2` evaluate a condition and call `VG_(assert_fail)` with tool context if it is false. `VG_(exit)` terminates with a status. `VG_(tool_panic)` prints a panic message and aborts. `VG_(assert_fail)` is the noreturn assertion backend. `VG_(show_sched_status)` prints thread, stack, and optional host-stack/status details for debugging.

## Control Flow

The assertion macros use `LIKELY` to keep the fast path cheap. On failure they pass the expression string, file, line, function, and optional formatted message to `VG_(assert_fail)` with `isCore` set to `False`. Panic and exit paths do not return.

## Dependencies

It includes `pub_tool_basics.h` for `VG_`, `Bool`, `Int`, `HChar`, `LIKELY`, and format attributes. It depends on the core assertion and scheduler-status implementations.

## Integration Points

All public tool code can use these macros for invariant checking. Failure output integrates with Valgrind's bug-reporting metadata supplied through `VG_(details_bug_reports_to)` in the tool interface.

## Risks

Assertions abort the whole Valgrind run, so they should protect internal invariants rather than user-triggered recoverable errors. `tl_assert2` format strings must match arguments. Excessive scheduler-status printing can be noisy and should remain diagnostic-only.

## Test and Build Signals

Signals include compile-time format checking for `tl_assert2`, deliberate assertion-failure tests that confirm tool-context output, noreturn warnings, and scheduler-status debug invocations with different boolean combinations.
