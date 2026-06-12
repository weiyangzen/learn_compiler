# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/src/range.rs

## Purpose
This file implements `TextRange`, a compact start/end range over `TextSize` offsets with a maintained `start <= end` invariant.

## Important APIs/Data Structures
`TextRange` stores private `start: TextSize` and `end: TextSize`. Constructors include `new`, `at`, `empty`, and `up_to`. Methods include `start`, `end`, `len`, `is_empty`, `contains`, `contains_inclusive`, `contains_range`, `intersect`, `cover`, `cover_offset`, `checked_add`, `checked_sub`, and `ordering`.

## Control Flow
Constructors establish the invariant, with `new` panicking if `end < start`. Manipulation methods compute new ranges with min/max, checked arithmetic, or offset comparisons. Operator impls use checked methods and panic with explicit overflow messages. Index impls convert `TextRange` into `Range<usize>` for `str` and `String`.

## Dependencies
The file depends on `TextSize`, `std::cmp`, `std::fmt`, and standard range/operator traits.

## Integration Points
`TextRange` is re-exported by `src/lib.rs`, serialized by `serde_impls.rs`, and validated by tests in `main.rs`, `indexing.rs`, and `serde.rs`.

## Risks
`TextRange::at` uses raw `u32` addition in a const context and can overflow if callers pass extreme values. String indexing still requires UTF-8 boundary correctness; `TextRange` only models byte offsets.

## Test/Build Signals
Tests cover containment, intersection, covering, offset coverage, indexing, serde validation, and common traits. Overflow behavior should be explicitly tested if arithmetic semantics change.
