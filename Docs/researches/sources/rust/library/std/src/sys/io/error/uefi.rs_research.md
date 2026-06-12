# Research: sources/rust/library/std/src/sys/io/error/uefi.rs

## Purpose
Maps UEFI `Status` values to Rust `io::ErrorKind` and human-readable status messages.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`.

## Control Flow
`errno` returns zero and interruption is always false. `decode_error_kind` matches `r_efi::efi::Status` values into Rust categories, while `error_string` returns specification-derived text or a fallback numeric status.

## Dependencies
Depends on `r_efi::efi::Status` and `crate::io`.

## Integration Points
Selected for `target_os = "uefi"`; supports UEFI filesystem/network adapters that expose status codes.

## Risks
Risks include incomplete status coverage, accidental message drift, and mapping broad UEFI statuses to `Other` where Rust has no narrower kind.

## Test/Build Signals
Signals are UEFI target builds and tests of APIs that surface EFI status errors.
