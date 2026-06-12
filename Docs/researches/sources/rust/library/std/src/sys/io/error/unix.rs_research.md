# Research: sources/rust/library/std/src/sys/io/error/unix.rs

## Purpose
Implements Unix-family errno access, mutation where supported, error-kind mapping, and `strerror_r` formatting.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`. It also exports `errno_location` and `set_errno` on supported targets.

## Control Flow
Cfg-specific externs locate thread-local errno on each Unix variant. `decode_error_kind` matches libc errno constants, with special handling for `EAGAIN`/`EWOULDBLOCK`. `error_string` calls `strerror_r` into a fixed buffer and lossily converts bytes to UTF-8.

## Dependencies
Depends on libc, C FFI bindings, `CStr`, target cfg link names, and `crate::io`.

## Integration Points
Used by `sys::io::mod.rs` for Unix-family targets and by many PAL wrappers through `io::Error::last_os_error` and retry-on-interrupted logic.

## Risks
Risks include target-specific errno symbol names, platforms without `set_errno`, duplicate constants, locale/encoding loss in `error_string`, and panicking if `strerror_r` unexpectedly fails.

## Test/Build Signals
Signals are broad Unix CI, syscall wrapper tests, and any target-specific build failures around errno symbol linkage.
