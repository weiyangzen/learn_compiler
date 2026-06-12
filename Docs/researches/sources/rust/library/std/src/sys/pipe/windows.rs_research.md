# Research: sources/rust/library/std/src/sys/pipe/windows.rs

## Purpose

This file implements anonymous pipe creation for Windows using `CreatePipe` and std's `Handle` wrapper.

## Important APIs/Data Structures

`Pipe` is aliased to `Handle`. The public function is `pipe`.

## Control Flow

`pipe` initializes read and write handles to `INVALID_HANDLE_VALUE`, calls `CreatePipe` with default security attributes and size, returns `last_os_error` on failure, or wraps both raw handles with `Handle::from_raw_handle`.

## Dependencies

The file depends on Windows raw handle conversion, `crate::sys::c`, `Handle`, `io`, and `ptr`.

## Integration Points

Windows process spawning and `Command::output` use this pipe implementation for child stdin/stdout/stderr. The returned `Handle` supports the I/O methods defined in `pal/windows/handle.rs`.

## Risks

Default `CreatePipe` inheritance/security behavior must match process-spawning expectations elsewhere. Raw handles must be wrapped exactly once to avoid leaks or double close.

## Test/Build Signals

Runtime tests should cover pipe read/write, EOF when one end closes, process stdio piping, handle ownership, and error behavior when `CreatePipe` fails.
