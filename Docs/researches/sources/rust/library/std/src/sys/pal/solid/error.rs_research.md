# Research: sources/rust/library/std/src/sys/pal/solid/error.rs

## Purpose
This file translates SOLID and SOLID-network error codes into human-readable names and `io::ErrorKind` values while reusing the underlying ITRON error infrastructure.

## Important APIs and Data Structures
It re-exports `ItronError` as `SolidError` plus `expect_success`. `SolidError::as_io_error` converts raw errors into `io::Error`. `error_name` and `decode_error_kind` map SOLID-specific `ER` values and delegate network or ITRON values to their respective modules.

## Control Flow
`error_name` returns `None` for non-error values, delegates values below `SOLID_NET_ERR_BASE` to network decoding, handles SOLID-specific constants, and falls back to ITRON decoding. `decode_error_kind` follows the same routing but maps only some SOLID errors to specific `ErrorKind` values.

## Dependencies
The file depends on `super::{abi, itron}`, `crate::io`, and `crate::sys::net`.

## Integration Points
It provides `crate::sys::error` behavior for the SOLID platform and is also accessible to reused ITRON code through the SOLID module layout.

## Risks
The routing boundary around `SOLID_NET_ERR_BASE` must match SOLID networking conventions. Unmapped SOLID-specific errors fall back to ITRON handling and may become less specific `ErrorKind` values.

## Test and Build Signals
No direct tests are present. Signals are target builds and behavior of I/O/networking tests that inspect error kinds.
