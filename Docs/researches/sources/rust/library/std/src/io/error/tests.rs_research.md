# Research: sources/rust/library/std/src/io/error/tests.rs

## Purpose

`error/tests.rs` validates the behavior and internal shape of `std::io::Error` across its supported representations. It focuses on size constraints, formatting, constant errors, raw OS errors, simple `ErrorKind` storage, static-message errors, custom boxed errors, and downcasting.

## Important APIs/Data Structures

- Uses `Error`, `ErrorKind`, `Repr`, `ErrorData`, `Custom`, `SimpleMessage`, and `const_error!` from the parent error module.
- Uses `crate::sys::io::{decode_error_kind, error_string}` to build expected OS debug output.
- Defines local custom error types `TestError`, `Bojji`, and `E` to exercise custom payload storage and downcasting.
- Uses `assert_matches!` to inspect internal `ErrorData` variants.

## Control Flow

`test_size` ensures `Error` remains no larger than two machine words. `test_debug_error` builds a nested custom error containing an OS error and verifies the exact debug structure, including decoded kind and platform error string.

`test_downcasting` checks borrowed, mutable, and owned access to a custom payload through `get_ref`, `get_mut`, and `into_inner`. `test_const` verifies that `const_error!` creates an `Error` with the expected kind, display string, and debug content.

Packing tests construct each representation kind and then inspect `repr.data()`: raw OS codes over a small signed range, simple `ErrorKind` values, simple static messages from local, const, and static contexts, and a custom boxed error.

`test_std_io_error_downcast` checks `Error::downcast`: success for a matching custom payload, failure that preserves the original custom error, and failure that preserves OS, simple, and static-message errors.

## Dependencies

The tests depend on private internals of `error.rs` and therefore live as a child test module. They also depend on the selected representation module through the `Repr` alias, making the same tests apply to either packed or unpacked storage.

The debug-format expectation depends on `sys::io::error_string` and `decode_error_kind`, so exact output is platform-informed.

## Integration Points

These tests are the primary signal for the integration contract between `Error` and its representation modules. They also verify that public APIs in `error.rs` preserve custom payload type identity and do not expose inner payloads for simple or OS errors.

The static-message tests exercise the `const_error!` macro path used by constants consumed in `io/mod.rs` and `io/impls.rs`.

## Risks

The tests inspect internals and exact debug strings, so they may require updates when private representation formatting changes even if public behavior remains acceptable. Conversely, this strictness is useful for catching unintended layout or debug regressions.

The OS debug test chooses error code `6`; expected kind and message come from the platform decoder. If platform mappings change, the test remains adaptive for the kind/message but still assumes the debug structure is unchanged.

## Test/Build Signals

Successful execution signals that `Error` size, representation decoding, static-message construction, custom payload ownership, and downcasting are coherent. On bitpacked targets, these tests complement the representation's static assertions and constructor debug assertions.
