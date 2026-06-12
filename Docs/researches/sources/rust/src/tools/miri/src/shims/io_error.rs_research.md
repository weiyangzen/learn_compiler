# Research: sources/rust/src/tools/miri/src/shims/io_error.rs

## Purpose
This file centralizes conversion between host `std::io` errors, target Unix errno values, Windows error constants, raw scalar errors, and Miri's per-thread last-error storage.

## Important APIs/Data Structures
`IoError` has variants for named libc errors, named Windows errors, host `io::Error`, and raw `Scalar` values. `UNIX_IO_ERROR_TABLE`, `UNIX_ERRNO_TABLE`, and `WINDOWS_IO_ERROR_TABLE` provide forward and reverse mappings. `EvalContextExt` exposes `last_error_place`, `set_last_error`, `get_last_error`, `io_error_to_errnum`, `try_errnum_to_io_error`, and helper return functions that set error and return `-1`.

## Control Flow
`last_error_place` lazily allocates a u32 machine allocation on the active thread. `set_last_error` normalizes the input into a target scalar by consulting the target family and constants. `io_error_to_errnum` maps `ErrorKind` to target constants. `try_errnum_to_io_error` reverses that mapping, using raw host errno on Unix hosts when possible. `try_unwrap_io_result` converts host IO success directly or stores the error and returns `-1`.

## Dependencies
The module depends on Miri scalar and allocation APIs, target family metadata, libc constants on Unix hosts, and Windows constant evaluation through `eval_windows`.

## Integration Points
File, filesystem, environment, time, eventfd, epoll, and platform syscall shims call these helpers to implement errno or last-error behavior consistently.

## Risks
Error mapping is best-effort and can lose target-specific detail through `ErrorKind`. Unsupported host errors terminate as unsupported. The Windows NTSTATUS conversion is intentionally coarse. Per-thread storage must remain correctly visited and isolated from normal program allocations.

## Test/Build Signals
Tests should cover Unix and Windows mappings, reverse mappings, raw errors, lazy allocation, per-thread separation, helper return widths, unmapped errors, and representative filesystem failures.
