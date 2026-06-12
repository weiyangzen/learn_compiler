# Research: sources/rust/library/std/src/sys/io/error/xous.rs

## Purpose
Provides a minimal Xous error backend that delegates message formatting to Xous FFI errors.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`.

## Control Flow
`errno` returns zero, interruption is false, decoding is always `Uncategorized`, and `error_string` converts the integer into `os::xous::ffi::Error` and formats it.

## Dependencies
Depends on `crate::os::xous::ffi::Error` and `crate::io::ErrorKind`.

## Integration Points
Selected for `target_os = "xous"` and used by Xous platform adapters.

## Risks
Risks include no useful `ErrorKind` discrimination and dependence on integer-to-Xous-error conversion for diagnostics.

## Test/Build Signals
Signals are Xous target builds and any tests validating formatted Xous errors.
