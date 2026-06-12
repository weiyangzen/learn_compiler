# Research: sources/rust/library/core/src/str/error.rs

## Purpose
Defines error types used by string parsing and UTF-8 validation: `Utf8Error` for byte-to-string conversion failures and `ParseBoolError` for boolean parsing failures.

## Important APIs/data structures
`Utf8Error` stores `valid_up_to: usize` and `error_len: Option<u8>`. Methods `valid_up_to()` and `error_len()` expose stable diagnostic information. `ParseBoolError` is a non-exhaustive unit-like struct.

## Control flow
`Utf8Error::error_len` maps internal `Option<u8>` to `Option<usize>` in a const-compatible match. `Display` for `Utf8Error` reports either an invalid byte sequence length or an incomplete sequence from an index. `ParseBoolError::Display` emits a fixed message.

## Dependencies
Uses `crate::error::Error` and `crate::fmt`. Both error types implement `Error`.

## Integration points
`converts.rs` returns `Utf8Error` from checked UTF-8 conversions. Boolean parsing elsewhere in core/std returns `ParseBoolError`.

## Risks
The internal `error_len` representation is `u8`, while the stable public API returns `usize`; changing this must preserve const behavior and stable formatting. Error messages are user-visible and effectively compatibility-sensitive.

## Test/build signals
No local tests. Signals include stability and const-stability attributes. Tests should cover `None` versus `Some(len)` UTF-8 errors, formatting text, cloning/equality, and `Error` trait behavior.
