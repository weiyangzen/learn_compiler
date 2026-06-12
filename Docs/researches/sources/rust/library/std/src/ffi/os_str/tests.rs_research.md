# Research: sources/rust/library/std/src/ffi/os_str/tests.rs

## Purpose

This file contains unit tests for the `std::ffi::os_str` module. It validates `OsString` capacity and mutation behavior, conversions among borrowed/owned/boxed/shared OS string forms, byte-slicing boundary rules, unstable split APIs, platform-specific invalid encoding handling, `CloneToUninit`, and debug formatting.

The test file is tightly coupled to private internals through `use super::*`, so it can inspect `inner` capacity/length and exercise APIs that are unstable or crate-private in normal downstream code.

## Important APIs and Data Structures

- `OsString`: tested for `with_capacity`, `capacity`, `push`, `clear`, `reserve`, `reserve_exact`, `default`, `leak`, `to_owned`, and conversion into boxed/shared forms.
- `OsStr`: tested for `new`, `is_empty`, `len`, `default`, `slice_encoded_bytes`, `split_at`, `split_at_checked`, `clone_to_uninit`, and `Debug`.
- `Box<OsStr>`, `Rc<OsStr>`, and `Arc<OsStr>`: tested for conversions from borrowed and owned OS strings.
- `Join<&OsStr>` on slices: tested with `&OsStr` and `OsString` elements and separators.
- Platform extension traits are used under `#[cfg(unix)]` and `#[cfg(windows)]`: `OsStrExt`, `OsStringExt::from_vec`, and `OsStringExt::from_wide`.
- `MaybeUninit` and `ptr` are used to test unsafe cloning into uninitialized storage.

## Control Flow

The first group of tests checks allocation and basic mutation: `with_capacity`, `clear`, `capacity`, `reserve`, and `reserve_exact` assert minimum capacity and logical length changes after pushes and clears. `test_os_string_leak` captures length/capacity before leaking, verifies encoded bytes, then reconstructs a `String` from raw parts to release the allocation in the test.

Conversion tests create known UTF-8 `OsStr` values and round-trip them through `Box<OsStr>`, `OsString`, `Rc<OsStr>`, and `Arc<OsStr>`. `test_os_str_clone_into` confirms `ToOwned::clone_into` replaces contents without losing preexisting capacity.

Slicing tests build strings containing ASCII plus two-, three-, and four-byte UTF-8 code points. Valid ranges must return expected `OsStr` slices. Invalid ranges use `#[should_panic]` or `split_at_checked(...).is_none()` to confirm out-of-bounds and mid-codepoint boundaries are rejected.

Platform branches exercise invalid native data. Unix tests use arbitrary bytes, including `0xFF` and partial UTF-8 prefixes, to ensure invalid bytes are not mistaken for valid boundaries but edges next to valid ASCII/UTF-8 can still be sliced. Windows tests use unpaired surrogate halves from `from_wide` to ensure slicing between surrogate code points is rejected while slicing before or after a surrogate at a valid edge succeeds.

The final tests validate `CloneToUninit` by cloning an `OsStr` into raw byte storage and into an existing `Box<OsStr>`, then check `Debug` formatting matches the corresponding Rust string for a simple UTF-8 input.

## Dependencies

- The tests depend directly on `super::*`, including private `inner` fields and unstable methods in `os_str.rs`.
- `crate::mem::MaybeUninit` and `crate::ptr` support the low-level clone-to-uninitialized-memory test.
- `crate::os::unix::ffi::{OsStrExt, OsStringExt}` provides invalid byte construction on Unix.
- `crate::os::windows::ffi::OsStringExt` provides surrogate construction on Windows.
- `Rc` and `Arc` are available from the parent module imports in `os_str.rs`.

## Integration Points

- These tests are compiled through `#[cfg(test)] mod tests;` in `os_str.rs`, so they run as part of the standard library's internal test build rather than as downstream integration tests.
- They verify behavior promised by public and unstable APIs in `OsString`/`OsStr`, especially the boundary contract shared by `as_encoded_bytes`, `slice_encoded_bytes`, `split_at`, and `from_encoded_bytes_unchecked`.
- Platform-specific tests connect the platform extension traits with the generic OS-string facade, ensuring Unix arbitrary bytes and Windows WTF-8/surrogate semantics are both respected.
- The `CloneToUninit` test links the transparent layout assumption in `OsStr` to allocation and cloning internals.

## Risks

- The tests inspect private `inner` fields and assume capacity behavior of the current `Buf` implementation, so representation changes may require coordinated test changes even if public behavior remains acceptable.
- `test_os_string_leak` uses `String::from_raw_parts` on a pointer derived from `&mut OsStr`; it is safe for the current ASCII fixture and representation but intentionally relies on implementation details.
- Platform branches leave gaps on any single test host: Unix-only invalid byte behavior and Windows-only surrogate behavior require separate target coverage.
- Some tests exercise unstable APIs; feature renames or changes to panic wording can break the tests independently of stable API behavior.
- Boundary behavior is delicate: tests cover representative invalid cases but cannot exhaust all possible mixed invalid/valid byte patterns.

## Test/Build Signals

- Expected passing signals include successful unit tests for capacity/reserve invariants, conversions, `slice_encoded_bytes`, `split_at_checked`, platform-specific invalid data, and `CloneToUninit`.
- Several tests are negative tests using `#[should_panic]`, including out-of-bounds slicing, mid-character slicing, Unix invalid boundary panics, and Windows surrogate-boundary panic.
- Unix-specific expected panic messages include `byte index 1 is not an OsStr boundary`; Windows surrogate slicing expects `byte index 3 lies between surrogate codepoints`.
- No standalone command was run for this report; signals are inferred from the listed test source.
