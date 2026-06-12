# Research: sources/rust/library/std/src/sys/io/error/sgx.rs

## Purpose
Maps Fortanix SGX ABI error codes into Rust I/O errors.

## Important APIs/Data Structures
Exports the target-local `errno`, `is_interrupted`, `decode_error_kind`, and `error_string` functions consumed by `std::io::Error` construction. The important data is the platform numeric error code and its mapping into `io::ErrorKind`.

## Control Flow
`errno` returns success because SGX usercalls report explicit results. `decode_error_kind` compares the integer code to `fortanix_sgx_abi::Error` discriminants, and `error_string` formats success, user-range errors, or the decoded kind.

## Dependencies
Depends on `fortanix_sgx_abi::{Error, RESULT_SUCCESS}` and `crate::io`.

## Integration Points
Selected for `target_vendor = fortanix` and `target_env = sgx`; used by SGX network and fd shims.

## Risks
Risks are manual if/else mapping drift when ABI variants change and reduced specificity for `Error::Other` mapped to `Uncategorized`.

## Test/Build Signals
Signals are SGX target builds and tests covering usercall failure conversions.
