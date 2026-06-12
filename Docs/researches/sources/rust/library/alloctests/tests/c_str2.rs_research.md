# Research: sources/rust/library/alloctests/tests/c_str2.rs

## Purpose
Provides broad tests for `CString` and `CStr`: construction, interior-NUL errors, borrowed and owned conversion, hashing, boxing, cloning into buffers, reference-counted conversion, const construction, indexing, and empty strings.

## Important APIs/Data Structures
Uses `alloc::ffi::CString`, `core::ffi::{CStr, FromBytesUntilNulError, c_char}`, `Rc`, `Arc`, hashing with `SipHasher13`, `assert_matches`, `from_bytes_with_nul`, `from_bytes_until_nul`, `into_boxed_c_str`, `to_owned`, and `clone_into`.

## Control Flow
Tests construct C strings from byte slices and Rust strings, assert success or structured error variants, convert among borrowed, owned, boxed, `Rc`, and `Arc` forms, compare hashes, and verify indexing and empty-string edge cases. One test intentionally panics for invalid empty range indexing.

## Dependencies
Depends on `alloc` FFI/string types, `core::ffi`, `core::hash`, and allocation-backed pointer types `Rc` and `Arc`.

## Integration Points
Covers FFI string behavior at the boundary between core borrowed C strings and alloc-owned CString storage. It complements the smaller `c_str.rs` file.

## Risks
Raw byte fixtures must maintain correct NUL placement. Hash comparisons should assert semantic consistency rather than fixed numeric values. Const constructor and indexing behavior are feature-gated and may change.

## Test/Build Signals
Test assertions and `should_panic` behavior are the main signals. Build failures indicate API or error-type changes in C string support.
