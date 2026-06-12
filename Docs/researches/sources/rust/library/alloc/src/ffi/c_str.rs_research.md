# Research: sources/rust/library/alloc/src/ffi/c_str.rs

## Purpose

This file implements owned C strings for `alloc`: `CString` and its allocation-backed conversions, error types, trait impls, and selected owned/borrowed interop for `CStr`. It provides safe constructors that enforce C-string invariants and unsafe constructors/raw-pointer APIs for FFI ownership transfer.

## Important APIs/Data Structures

- `CString { inner: Box<[u8]> }` owns a nul-terminated byte buffer.
- `CString` invariants: the buffer is nonempty, ends with exactly one nul byte, and has no interior nul byte. Unsafe constructors can bypass the interior-nul check but must still uphold documented requirements.
- `NulError(usize, Vec<u8>)` reports the first interior nul found by `CString::new`.
- `FromVecWithNulError { error_kind, bytes }` distinguishes interior nul from missing final nul for `from_vec_with_nul`.
- `IntoStringError { inner: CString, error: Utf8Error }` preserves the original C string when UTF-8 conversion fails.
- Key constructors/converters include `CString::new`, `from_vec_unchecked`, `from_vec_with_nul`, `from_vec_with_nul_unchecked`, `from_raw`, `into_raw`, `into_string`, `into_bytes`, `into_bytes_with_nul`, `as_bytes`, `as_bytes_with_nul`, `as_c_str`, and `into_boxed_c_str`.
- Trait impls cover `Drop`, `Deref<Target = CStr>`, `Debug`, `Default`, `Borrow<CStr>`, `FromStr`, `TryFrom<CString> for String`, `ToOwned for CStr`, conversions among `CString`, `Box<CStr>`, `Cow<CStr>`, `Rc<CStr>`, `Arc<CStr>`, `Vec<u8>`, `Vec<NonZero<u8>>`, and equality between owned/borrowed C-string forms.

## Control Flow

`CString::new` uses a local specialization trait to handle general `Into<Vec<u8>>` inputs and optimized borrowed byte/string inputs. It searches for nul bytes with `memchr`; on success it appends a trailing nul via `_from_vec_unchecked`, and on failure returns `NulError` with the offending position and original/copied bytes.

Raw ownership transfer flows through `into_raw`, which consumes the boxed buffer and returns a mutable C pointer, and `from_raw`, which calls C `strlen`, rebuilds a mutable slice including the terminator, and takes ownership through `Box::from_raw`. Byte/string conversions remove or preserve the final nul as documented. `into_string` validates UTF-8 after dropping the terminator and reconstructs a `CString` inside `IntoStringError` on failure.

Conversions to `Box`, `Rc`, and `Arc` generally reinterpret or copy nul-terminated byte buffers as `CStr` fat pointers. `Drop` writes nul to the first byte before deallocation, limiting accidental reuse of stale pointers in unsafe code.

## Dependencies

The file depends on `core::ffi::{CStr, c_char}`, `core::slice::memchr`, `core::str`, `core::{fmt, mem, ops, ptr, slice}`, `NonZero`, `Utf8Error`, and alloc types `Box`, `Cow`, `Rc`, `String`, `Vec`, and conditionally `Arc`. `from_raw` declares an external `strlen` supplied by libc or compiler builtins.

## Integration Points

`ffi/mod.rs` re-exports `CString`, `NulError`, `FromVecWithNulError`, and `IntoStringError` from this module. `CString` dereferences to `core::ffi::CStr`, so borrowed C-string behavior largely comes from core while owned allocation and cloning live here. FFI callers use `as_ptr` through `Deref<CStr>` for borrowed calls and `into_raw`/`from_raw` for ownership transfer.

## Risks

Raw-pointer ownership is the highest-risk area: `from_raw` must only receive pointers from `CString::into_raw`, and C code must not alter the string length before ownership returns. Unsafe constructors can create invalid `CString` values if callers pass buffers with interior or missing nul bytes. Reinterpreting boxed, `Rc`, or `Arc` `[u8]` buffers as `CStr` relies on layout and nul invariants. `CString::new` specialization must preserve the original bytes in error cases and avoid allocation regressions. `Drop` mutates the buffer, so code must not observe a `CString` after logical destruction.

## Test/Build Signals

This file is mostly documented with examples that serve as doctests for constructors, byte accessors, raw conversion, UTF-8 conversion, error accessors, and owned/borrowed conversions. Additional validation should include unit tests for interior nul detection, missing final nul detection, invalid UTF-8 preservation, `Vec<NonZero<u8>>` conversion, `ToOwned::clone_into` allocation reuse, and cfg-dependent `Arc<CStr>` conversions on targets with pointer atomics.
