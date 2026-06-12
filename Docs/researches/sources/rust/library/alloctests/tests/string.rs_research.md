# Research: sources/rust/library/alloctests/tests/string.rs

## Purpose

This file tests allocation-backed `String` behavior. It covers construction, UTF-8 and UTF-16 conversion, lossy decoding, mutation, slicing-sensitive operations, range replacement, draining, reserving capacity, fallible allocation, `Cow` conversion, and concat formatting.

## Important APIs/data structures

- `IntoCow<'a, B>` is a local helper trait implemented for `String` and `&str` so tests can compare owned and borrowed `Cow<str>` values uniformly.
- Conversion APIs under test include `String::from`, `parse::<String>`, `String::from_utf8`, `FromUtf8Error::into_utf8_lossy`, `String::from_utf8_lossy`, `String::from_utf16`, and `String::from_utf16_lossy`.
- Mutation APIs include `as_mut_vec`, `push_str`, `push`, `pop`, `split_off`, `truncate`, `clear`, addition, `remove`, `remove_matches`, `retain`, `insert`, `drain`, `replace_range`, `replace_first`, `replace_last`, `extend`, and `into_boxed_str`.
- Fallible-capacity tests use `String::try_with_capacity`, `try_reserve`, `try_reserve_exact`, and `TryReserveErrorKind::CapacityOverflow`.
- `EvilRange` implementations of `RangeBounds<usize>` use `Cell<bool>` to verify that `replace_range` handles unstable range-bound values safely.

## Control flow

The suite proceeds from construction and encoding conversions into mutation operations. UTF-8 and UTF-16 tests compare success, detailed error information, invalid surrogate handling, and replacement-character insertion. Boundary-sensitive tests assert panics for out-of-bounds or non-character-boundary positions. `retain` catches a panic mid-filter and then validates that the remaining bytes are still valid UTF-8. Range replacement tests cover inclusive, unbounded, empty, overflow, and adversarial bound cases. The final section checks capacity growth and overflow classification, then simple conversions from `char` and string concatenation.

## Dependencies

The file depends on `std::borrow::Cow`, `std::cell::Cell`, `std::collections::TryReserveErrorKind::*`, `std::ops::{Bound, RangeBounds}` plus bound variants, `std::{assert_matches, panic, str}`, and allocation-backed `String`/`Vec`. Miri gates skip OOM-signaling tests for fallible allocation.

## Integration points

These tests exercise public `String` APIs and their relationship to `str` invariants. They integrate with panic-unwind behavior for `retain`, with allocator error reporting through `TryReserveErrorKind`, and with the pattern API through `remove_matches`, `replace_first`, and `replace_last`. The file also verifies that unsafe access through `as_mut_vec` can preserve valid `String` contents when used correctly.

## Risks

Several tests intentionally rely on exact panic paths and exact `CapacityOverflow` classification, which can be platform-dependent near `isize::MAX` and `usize::MAX`. The unsafe `as_mut_vec` test is only valid because it appends valid ASCII bytes. The adversarial `RangeBounds` cases protect against double-reading inconsistent bounds, but they also make the tests sensitive to implementation detail around range normalization. OOM behavior is not tested under Miri.

## Test/build signals

Each function is a standard `#[test]`; expected panics are marked with `#[should_panic]` and sometimes with expected messages. `#[cfg_attr(not(panic = "unwind"), ignore)]` gates the `retain` panic recovery test, and `#[cfg_attr(miri, ignore)]` gates fallible allocation tests that require real OOM signaling. Successful execution indicates that `String` preserves UTF-8 invariants, capacity contracts, and mutation semantics.
