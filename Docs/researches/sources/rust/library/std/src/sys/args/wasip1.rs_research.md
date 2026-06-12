# Research: sources/rust/library/std/src/sys/args/wasip1.rs

## Purpose
Retrieves WASI preview 1 command-line arguments through raw WASI libc-style APIs.

## Important APIs/Data Structures
Re-exports common `Args`, defines `args()` and internal `maybe_args() -> Option<Vec<OsString>>`.

## Control Flow
`maybe_args` calls `wasip1::args_sizes_get`, allocates argv and byte buffers with capacity, calls `args_get`, sets argv length, then converts each C string pointer to an `OsString` using WASI `OsStrExt`. `args()` returns an empty vector if any step fails.

## Dependencies
Depends on `wasip1`, `CStr`, WASI `OsStrExt`, and common `Args`.

## Integration Points
Selected by `args/mod.rs` for WASI p1. It uses the raw ABI distinct from p2/p3 component APIs.

## Risks
Unsafe vector length setting depends on `args_get` initializing exactly the argv entries. Failure collapses to empty args, which can hide host errors.

## Test/Build Signals
Build signal is WASI p1 cfg. Runtime tests should validate buffer sizing, UTF-8/byte preservation, and error fallback.
