# Research: sources/valgrind/include/pub_tool_errormgr.h

## Purpose

`pub_tool_errormgr.h` exposes the public tool interface to Valgrind's error manager and suppression machinery. Tools use it to record errors, describe suppressions, and inspect error or suppression records passed back through callbacks.

## Important APIs and Data Structures

`ErrorKind` and `SuppKind` are signed integer tool-defined classifiers. `Error` and `Supp` are opaque core-owned records. Error accessors include `VG_(get_error_where)`, `VG_(get_error_kind)`, `VG_(get_error_address)`, `VG_(get_error_string)`, and `VG_(get_error_extra)`. `VG_(maybe_record_error)` records or coalesces repeated errors. `VG_(unique_error)` supports one-off suppressible errors without recording. `VG_(get_line)` reads suppression-file lines. Suppression accessors and mutators include `VG_(get_supp_kind)`, `VG_(get_supp_string)`, `VG_(get_supp_extra)`, `VG_(set_supp_kind)`, `VG_(set_supp_string)`, and `VG_(set_supp_extra)`.

## Control Flow

When a tool detects a problem, it calls `maybe_record_error` with a thread, kind, optional address, optional stable string, and optional extra payload. The error manager deduplicates by tool callbacks registered through `VG_(needs_tool_errors)`, tracks counts, applies suppressions, and later invokes pretty-printers. Suppression parsing calls tool recognition and extra-info callbacks, using the setters in this header.

## Dependencies

It includes `pub_tool_execontext.h` for `ExeContext` and `VgRes`. It depends on the error manager implementation and on callbacks registered in `pub_tool_tooliface.h`.

## Integration Points

This header connects tool instrumentation errors to Valgrind output, suppression files, generated suppressions, gdb attach decisions, and stack traces. It is central for Memcheck-style diagnostics and any tool with suppressible errors.

## Risks

The `s` string must be stable and not instance-specific; embedding addresses, offsets, or changing strings across releases breaks suppression matching. `extra` is copied only when needed and must match the size returned by tool callbacks. Misclassified kinds or suppression names can cause missed or overbroad suppressions.

## Test and Build Signals

Signals include duplicate-error coalescing tests, suppression parse and match tests, generated suppression round-trips, `unique_error` suppression behavior, and output tests with stack traces. Build signals include complete `needs_tool_errors` callback implementations when tool errors are enabled.
