# Research: sources/rust/library/coretests/tests/tuple.rs

## Purpose

This file verifies derived and built-in tuple behavior for cloning, equality, ordering, and debug formatting. It focuses on the public trait semantics users observe when working with tuples of different arities and element types.

## Important APIs and Data Structures

- Tuple values: one-element, two-element, and three-element tuples are used directly.
- `Clone`: exercised with `(1, "2").clone()`.
- `PartialEq` and `Eq`-compatible comparisons: exercised through `assert_eq!` and `assert_ne!`.
- `PartialOrd`: exercised through `<`, `<=`, `>`, and `>=`, including `f64::NAN` cases.
- `Ord`: exercised through `cmp`.
- `Debug`: exercised through `format!("{:?}", tuple)`.
- `std::cmp::Ordering::{Equal, Greater, Less}`: imported as expected comparison results.

## Control Flow

- `test_clone` clones a two-element tuple and checks equality with the original.
- `test_partial_eq` compares two three-element integer tuples for reflexive equality and pairwise inequality.
- `test_partial_ord` checks lexicographic ordering for integer tuples, then validates partial-order behavior when a `NaN` appears in either the first or later compared element.
- `test_ord` checks `cmp` results for integer tuples using `Equal`, `Less`, and `Greater`.
- `test_show` formats tuples of arity one, two, and three and verifies exact debug strings, including the required trailing comma for a one-tuple.

## Dependencies

- Imports only `std::cmp::Ordering::{Equal, Greater, Less}`.
- Uses standard tuple trait implementations, `f64::NAN`, `format!`, and test macros.
- Does not depend on helper modules, generated data, or platform-specific behavior.

## Integration Points

- Confirms tuple trait implementations line up with lexicographic comparison semantics used throughout the language and standard library.
- The `NaN` assertions connect tuple `PartialOrd` behavior to element-level partial ordering: later elements are only relevant if earlier elements compare equal.
- Debug string checks protect exact formatting consumed by diagnostics, tests, and snapshot-style assertions.

## Risks

- The file covers only small tuple arities, although tuple trait implementations exist for many arities.
- Ordering tests use homogeneous integer triples except for the floating-point partial-order cases, so mixed-type tuple formatting or comparison is not explored beyond clone/debug examples.
- Exact debug output tests are intentionally brittle against formatting changes.
- The `NaN` cases cover representative short-circuit behavior but not every comparison permutation.

## Test and Build Signals

- Passing tests signal that tuple `Clone`, equality, partial ordering, total ordering, and `Debug` formatting remain compatible with expected language-level behavior.
- Failures in the `NaN` section are strong indicators of a regression in lexicographic partial comparison or floating-point partial-order propagation.
- The file is self-contained and should run under the normal coretests test harness.
