# Research: sources/rust/library/alloctests/tests/sort/partial.rs

## Purpose
Tests partial sorting APIs over explicit ranges and randomized patterns. It verifies that selected ranges are sorted while preserving the expected partition relationship with elements outside the range.

## Important APIs/Data Structures
Uses helpers `check_is_partial_sorted` and `check_is_partial_sorted_ranges`, `RangeBounds`, `Range`, `slice`, `Debug`, and pattern generators from `super::patterns`.

## Control Flow
The helper clones input data, applies partial sorting over a range, then checks ordering inside the selected range and boundary relationships around it. Tests run basic fixed cases and randomized pattern cases from the sort pattern module.

## Dependencies
Imports `std::fmt::Debug`, `std::ops::{Range, RangeBounds}`, `std::slice`, and `super::patterns`. It relies on nightly slice partial-sort APIs enabled at the root.

## Integration Points
Connects generated sort patterns to partial sorting behavior in the standard slice API. It is compiled through `sort/mod.rs`.

## Risks
Range-bound handling is easy to get subtly wrong at empty, full, start-unbounded, and end-unbounded ranges. Randomized tests need reproducible seeds when debugging failures.

## Test/Build Signals
Assertions from the helper validate sorted ranges and partition properties. Failures identify incorrect partial-sort behavior for fixed or generated inputs.
