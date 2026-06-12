# Research: sources/rust/library/std/src/sys/io/error/motor.rs

## Purpose
Maps Motor OS runtime error codes into Rust I/O errors while acknowledging that Motor has no meaningful thread-local last errno.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`.

## Control Flow
`errno` returns an `Unknown` Motor code because I/O completion errors may originate from background runtime paths. `decode_error_kind` bounds-checks the raw code, converts it to `moto_rt::Error`, and matches known variants. `error_string` formats the runtime error.

## Dependencies
Depends on `moto_rt::Error`, `moto_rt::ErrorCode`, and `crate::io`.

## Integration Points
Selected for `target_os = "motor"`; used alongside Motor networking and terminal backends.

## Risks
Risks are semantic ambiguity from no true last-error model, incomplete mapping for future `moto_rt::Error` variants, and treating out-of-range values as `Uncategorized`.

## Test/Build Signals
Signals are Motor target builds and tests that check runtime error conversion from file/network APIs.
