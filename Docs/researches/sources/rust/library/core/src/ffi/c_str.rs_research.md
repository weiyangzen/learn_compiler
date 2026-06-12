# Research: sources/rust/library/core/src/ffi/c_str.rs

## Purpose

This file defines `core::ffi::CStr`, the borrowed dynamically sized view of a nul-terminated C string, plus its construction errors and byte iterator. It provides the safe and unsafe conversion boundary between raw C string pointers or nul-terminated byte slices and Rust-facing borrowed string-like APIs.

## Important APIs and Data Structures

- `pub struct CStr { inner: [c_char] }` is a transparent unsized wrapper over a nul-terminated byte slice, represented internally as `c_char` but exposed as bytes or UTF-8 text.
- `FromBytesWithNulError` reports either an interior nul position or missing terminator for `from_bytes_with_nul`.
- `FromBytesUntilNulError` reports that no nul was found for `from_bytes_until_nul`.
- `CStr::from_ptr` is the unsafe raw pointer constructor. It computes length with `strlen`, then forms a byte slice including the terminator and delegates to `from_bytes_with_nul_unchecked`.
- `CStr::from_bytes_until_nul` scans for the first nul and returns the prefix through that nul.
- `CStr::from_bytes_with_nul` requires exactly one nul at the end.
- `CStr::from_bytes_with_nul_unchecked` performs the internal DST cast from `[u8]` to `CStr`; in const evaluation it asserts the invariant, while at runtime it only debug-asserts the trailing nul.
- Accessors include `as_ptr`, `count_bytes`, `is_empty`, `to_bytes`, `to_bytes_with_nul`, `to_str`, `display`, and `as_c_str`.
- `Bytes<'a>` is an unstable iterator over bytes before the nul terminator. It stores a non-null moving pointer plus a lifetime marker instead of a slice length.

## Control Flow

Safe constructors begin by using `slice::memchr` to locate nul bytes. `from_bytes_until_nul` truncates at the first nul and then calls the unchecked constructor; `from_bytes_with_nul` accepts only the case where the first nul is also the last byte, otherwise returning a precise error. `from_ptr` follows the C-style path: call the file-local `strlen`, build `slice::from_raw_parts(ptr.cast(), len + 1)`, then reuse the unchecked byte-slice conversion.

The unchecked constructor uses `const_eval_select`. In const contexts it walks backward from the terminator and asserts non-empty, terminator-at-end, and no interior nul; in runtime contexts it performs a debug assertion and casts `&[u8]` to `&CStr`.

Formatting and comparisons route through byte views. `Debug` prints via `crate::bstr::ByteStr`, ordering compares `to_bytes()` rather than `[c_char]` to avoid platform signedness differences, and range indexing validates that the starting offset still leaves a non-empty nul-terminated tail.

`Bytes::next` reads the current byte, returns `None` if it is nul, or advances the pointer by one and yields the byte. Its `count` method delegates to the same `strlen` helper.

## Dependencies

The file depends on `crate::ffi::c_char`, `crate::slice::memchr`, `crate::intrinsics::const_eval_select`, `crate::ptr::NonNull`, `crate::{fmt, ops, range, slice, str}`, and `crate::bstr::ByteStr`. The runtime `strlen` path declares an unsafe extern C `strlen` that is expected to be provided by libc or compiler builtins.

## Integration Points

`CStr` is re-exported by `core::ffi::mod.rs`, is marked with `#[lang = "CStr"]` and `#[rustc_diagnostic_item = "cstr_type"]`, and supports C string literals through the compiler. It is used by FFI wrappers that exchange `*const c_char` while keeping Rust APIs borrowed and lifetime-aware. The implementation intentionally relies on private standard-library knowledge that `CStr` is layout-compatible with `[u8]`, even though that layout is not a public FFI signature guarantee.

## Risks

The primary risk is unsafe boundary misuse: `from_ptr` requires a non-null, readable, single-allocation buffer with a nul within `isize::MAX`, and the returned memory must not mutate for the borrowed lifetime. Runtime `from_bytes_with_nul_unchecked` trusts callers outside debug assertions, so invalid slices can create references with broken `CStr` invariants. The `Bytes` iterator is pointer-only and depends on the original string staying valid and nul-terminated. `as_ptr` can easily outlive the backing object if called on temporaries.

## Test and Build Signals

The file includes many doctest examples covering pointer construction, byte-slice construction errors, UTF-8 conversion, indexing, and iterator behavior. Build signals include const-stability attributes on key constructors and accessors, feature gates for unstable APIs such as `cstr_bytes` and `cstr_display`, and the runtime dependency that a `strlen` symbol or compiler builtin is available.
