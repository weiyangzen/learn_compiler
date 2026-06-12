# Research: sources/rust/library/std/src/sys/pal/itron/error.rs

## Purpose
Maps μITRON error codes into Rust error handling, display strings, and abort/panic helpers.

## Important APIs/Data Structures
`ItronError { er }` wraps a raw `abi::ER`. APIs include `new`, `err_if_negative`, `as_raw`, `Display`, `error_name`, `is_interrupted`, `decode_error_kind`, `expect_success`, `expect_success_aborting`, `fail`, and `fail_aborting`.

## Control Flow
Negative return codes become `ItronError`; nonnegative codes pass through. `decode_error_kind` maps selected kernel errors to `io::ErrorKind`. `expect_success` panics on failure unless already panicking, in which case it aborts; `expect_success_aborting` always aborts on failure.

## Dependencies
Depends on `abi`, `fmt`, `io`, `crate::sys::error::error_name` extension hook, `crate::thread::panicking`, and `rtabort!`.

## Integration Points
Used by ITRON task, time, parking, and synchronization code to normalize raw kernel service-call results.

## Risks
Unmapped errors become `Uncategorized`, which may hide precise failure causes. The panic-vs-abort distinction is important for low-level synchronization paths. Display delegates first to a platform extension hook, so names can differ by target.

## Test/Build Signals
Unit tests could check every known error code mapping. Integration signals are correct behavior when service calls return `E_RLWAI`, `E_TMOUT`, allocation failures, and unexpected kernel errors.
