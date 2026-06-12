# Research: sources/rust/library/coretests/tests/array.rs

## Purpose

Tests array APIs, array iterators, conversion from slices, initialization helpers, splitting, equality, const operations, and drop safety.

## Important APIs and Data Structures

Important APIs are `array::from_ref`, `array::from_mut`, `TryFrom` for arrays, array `IntoIterator`, `array::from_fn`, `array::try_from_fn`, `split_array_ref/mut`, `rsplit_array_ref/mut`, `array::map`, `Cell`, `NonZero`, `AtomicUsize`, and `catch_unwind_silent`.

## Control Flow

The file runs many focused tests: iterator collection/order/length/drop behavior, panic-safe default/map/from_fn paths, split bounds panics, advance-by behavior from both ends, mixed equality, fold/rfold, and const array operations.

## Dependencies

Depends on `core::cell::Cell`, `core::num::NonZero`, `core::sync::atomic`, `core::array`, panic catching when unwinding is available, and standard test harness attributes.

## Integration Points

Included in the coretests test tree and validates core array APIs used across the language and library.

## Risks

Several tests are gated or ignored when unwinding is unavailable, so abort-panic configurations have less drop-safety coverage. Drop-count tests are sensitive to exact iterator ownership semantics.

## Test and Build Signals

Test signals are passing normal tests, expected panics for out-of-bounds splits, and cfg-gated panic/drop tests under unwind-capable builds.
