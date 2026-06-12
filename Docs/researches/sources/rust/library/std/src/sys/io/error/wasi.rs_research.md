# Research: sources/rust/library/std/src/sys/io/error/wasi.rs

## Purpose
Implements WASI errno access, mutation, error-kind mapping, and string formatting.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`. It also provides `set_errno` for code paths that need to emulate libc errno behavior.

## Control Flow
Reads and writes a thread-local imported `errno`; maps WASI/libc errno constants to Rust kinds; formats errors with `libc::strerror_r` and strict UTF-8 conversion.

## Dependencies
Depends on WASI libc bindings, `CStr`, and `crate::io`.

## Integration Points
Selected for `target_os = "wasi"`; used by WASI fd and networking shims.

## Risks
Risks include strict `unwrap` on UTF-8 error strings, mapping drift against WASI libc, and the special `EWOULDBLOCK` handling differing from Unix's possible `EAGAIN` alias.

## Test/Build Signals
Signals are WASI p1/p2/p3 target builds and tests that inspect `ErrorKind` from WASI APIs.
