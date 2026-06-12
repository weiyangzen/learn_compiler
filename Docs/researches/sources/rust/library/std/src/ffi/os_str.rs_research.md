# Research: sources/rust/library/std/src/ffi/os_str.rs

## Purpose

This file defines the standard library's platform-neutral OS string facade: owned `OsString`, borrowed `OsStr`, and the `Display<'a>` adapter. It bridges Rust UTF-8 strings and platform-native string representations without promising that the internal representation is the platform ABI representation. The implementation delegates storage and encoding details to `crate::sys::os_str::{Buf, Slice}` while exposing stable conversions, capacity management, comparison, hashing, lossy display, byte-encoding access, and collection conversions.

The file is also the main public contract for the unspecified self-synchronizing OS-string byte encoding used by `as_encoded_bytes`, `from_encoded_bytes_unchecked`, `slice_encoded_bytes`, and `split_at`. The documentation repeatedly warns that invalid/non-UTF-8 encoded bytes are only meaningful within the same Rust version and target platform.

## Important APIs and Data Structures

- `pub struct OsString { inner: Buf }`: owned, mutable OS string buffer. It provides construction (`new`, `with_capacity`, `From<String>`, `From<&T>`), mutation (`push`, `clear`, `reserve`, `reserve_exact`, `try_reserve`, `try_reserve_exact`, `shrink_to_fit`, `shrink_to`, unstable `truncate`), conversion (`into_string`, `into_encoded_bytes`, `into_boxed_os_str`, `leak`), and internal plumbing (`FromInner`, `IntoInner`, `extend_from_slice_unchecked`).
- `#[repr(transparent)] pub struct OsStr { inner: Slice }`: borrowed OS string slice. Layout compatibility with `Slice` is relied on by `from_inner`, `from_inner_mut`, and `CloneToUninit`, but the comments state that external code must not rely on this layout.
- `pub struct Display<'a> { os_str: &'a OsStr }`: formatting adapter returned by `OsStr::display`, using lossy/platform display semantics for `{}` and debug-style escaping through its `Debug` impl.
- `OsStr` core APIs include `new`, unsafe `from_encoded_bytes_unchecked`, `to_str`, `to_string_lossy`, `to_os_string`, `is_empty`, `len`, `into_os_string`, unstable `split_at`, unstable `split_at_checked`, `as_encoded_bytes`, unstable `slice_encoded_bytes`, ASCII case methods, `eq_ignore_ascii_case`, `display`, and unstable `as_os_str`.
- Conversion and ownership impls cover `Box<OsStr>`, `Rc<OsStr>`, `Arc<OsStr>`, `Cow<'_, OsStr>`, `FromStr`, `Borrow`, `ToOwned`, `AsRef<OsStr>` for `OsStr`, `OsString`, `str`, and `String`, and iterator/extend support for `OsString`, `&OsStr`, and `Cow<OsStr>`.
- Equality, ordering, and hashing are based on encoded bytes for `OsStr`; `OsString` delegates to `OsStr`. The `impl_cmp!` macro adds cross-type comparisons among `OsString`, `OsStr`, references, and `Cow`.

## Control Flow

Construction and conversion are intentionally shallow wrappers. `OsString::new` creates a `Buf` from an empty `String`; `From<String>` moves UTF-8 data into `Buf`; `From<&T>` specializes `str` and `String` to preserve known-UTF-8 properties and otherwise calls `to_os_string`. Borrowing flows through `Index<RangeFull>`, `Deref`, and `DerefMut`, which reinterpret `Buf` slices as `OsStr`.

Mutation methods mostly forward to `Buf`, with two important specialization points. `OsString::push` uses specialization so `str` and `String` append through `Buf::push_str`, while other `AsRef<OsStr>` values append a `Slice`. The unsafe crate-private `extend_from_slice_unchecked` bypasses normal encoding handling and documents the surrogate-joining precondition needed for Windows/WTF-8-style encodings.

`OsStr::split_at` and `slice_encoded_bytes` first validate public boundaries through `Slice::check_public_boundary` or `try_check_public_boundary`, then slice `as_encoded_bytes` and reconstruct `&OsStr` with unsafe `from_encoded_bytes_unchecked`. `split_at_checked` returns `None` instead of panicking when the boundary is invalid. These APIs rely on the encoding's self-synchronizing property: splits are valid at the start/end, immediately before a valid non-empty UTF-8 substring, or immediately after one.

Box/Rc/Arc conversions convert between `Slice`/`Buf` allocation types and `OsStr` allocation types by raw-pointer casts. These casts are concentrated in conversion impls and rely on `OsStr` being transparent over `Slice`. Iterator collection optimizes owned input by reusing the first `OsString` buffer before appending remaining entries.

## Dependencies

- `crate::sys::os_str::{Buf, Slice}` supplies all platform-specific representation, allocation, encoding validation, lossy conversion, ASCII operations, comparison/debug formatting, and shared/boxed allocation conversions.
- `crate::sys::{AsInner, FromInner, IntoInner}` exposes internal wrappers for platform extension traits and other std internals.
- `crate::borrow::{Borrow, Cow}`, `crate::rc::Rc`, `crate::sync::Arc`, and boxed allocation APIs implement borrowed/owned/shared conversions.
- `crate::collections::TryReserveError`, `crate::fmt`, `crate::hash`, `crate::ops`, `crate::slice`, `crate::str::FromStr`, and `core::clone::CloneToUninit` support standard trait surface and unstable allocation/cloning APIs.
- The file includes `mod tests` only under `#[cfg(test)]`.

## Integration Points

- `std::ffi` re-exports these types as the public OS-string abstraction used throughout `std::env`, `std::path`, process APIs, filesystem APIs, and platform extension modules.
- Platform extension traits in `std::os::{unix, windows, wasi,...}::ffi` depend on the internal `Buf`/`Slice` representation exposed through `AsInner`, `FromInner`, and `IntoInner`.
- `Path` and `PathBuf` are built on `OsStr`/`OsString` elsewhere in std; capacity semantics and byte-boundary slicing here affect path manipulation behavior.
- `fmt::Debug`, `Display`, `Hash`, `Ord`, `Borrow`, `ToOwned`, `FromIterator`, and `Join` integrate OS strings with standard collections, formatting, and generic APIs.
- Diagnostic items such as `OsString`, `OsStr`, and `os_string_as_os_str` let the compiler and diagnostics identify these library types specially.

## Risks

- The unsafe byte reconstruction APIs can create invalid OS strings if callers mix bytes from different Rust versions, targets, or arbitrary external data. That risk is documented but cannot be enforced by the type system.
- Raw pointer casts for `Box`, `Rc`, and `Arc` conversions rely on layout compatibility with `Slice`; any internal representation change must preserve the required invariants or update all casts together.
- Boundary validation is subtle, especially around invalid UTF-8 on Unix and surrogate halves on Windows. Incorrect `check_public_boundary` behavior in `Slice` could make `slice_encoded_bytes`, `split_at`, or `truncate` unsound.
- `extend_from_slice_unchecked` bypasses surrogate joining and can violate platform encoding if its preconditions are wrong.
- Ordering and hashing use the unspecified encoded representation, so their cross-version/platform stability must not be assumed.
- `leak` intentionally leaks allocation ownership and returns a caller-chosen lifetime; tests manually reconstruct a `String` to avoid a permanent test leak, which depends on the valid UTF-8 fixture.

## Test/Build Signals

- The sibling `tests.rs` exercises capacity, reserve behavior, clear, leak, boxed/shared conversions, `clone_into`, slice/split boundaries, platform-specific invalid encoding cases, `CloneToUninit`, join, defaults, and debug formatting.
- The file uses many stability attributes and unstable feature gates: `os_str_bytes`, `os_str_slice`, `os_str_split_at`, `os_string_truncate`, `clone_to_uninit`, `slice_concat_ext`, `str_as_str`, and `const_convert`. Build failures are likely if a feature gate, stability attribute, or diagnostic item is inconsistent with the compiler's library stability checks.
- Platform behavior must be tested on Unix and Windows because invalid byte and surrogate-boundary cases differ.
- No standalone command was run for this report; signals are inferred from the local source and test coverage in the listed files.
