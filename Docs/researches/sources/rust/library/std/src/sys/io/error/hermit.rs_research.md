# Research: sources/rust/library/std/src/sys/io/error/hermit.rs

## Purpose
Maps Hermit ABI errno values into Rust I/O error semantics.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`.

## Control Flow
`errno` reads `hermit_abi::get_errno`; `is_interrupted` checks `EINTR`; `decode_error_kind` matches common Hermit errno constants; `error_string` delegates to Hermit ABI formatting.

## Dependencies
Depends on `hermit_abi` and `crate::io`.

## Integration Points
Selected for `target_os = "hermit"` by the error dispatcher and used by Hermit socket and file descriptor wrappers.

## Risks
Risks are incomplete errno coverage and drift between Hermit ABI constants and std's `ErrorKind` set.

## Test/Build Signals
Signals are Hermit target builds plus network/filesystem tests that assert `ErrorKind` behavior.
