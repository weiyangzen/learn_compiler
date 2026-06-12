# Research: sources/rust/library/core/src/cmp.rs

## Purpose

`cmp.rs` defines Rust's core comparison and ordering traits, helper types, free comparison functions, and primitive/reference implementations. It is the language-facing home for `PartialEq`, `Eq`, `PartialOrd`, `Ord`, `Ordering`, and `Reverse`.

## Important APIs and Data Structures

- `PartialEq<Rhs>` is the `#[lang = "eq"]` trait behind `==` and `!=`, with required `eq` and default `ne`.
- `Eq` refines `PartialEq<Self>` with reflexivity and hidden derive assertion methods.
- `Ordering` is the `#[lang = "Ordering"]`, `#[repr(i8)]` enum with `Less = -1`, `Equal = 0`, and `Greater = 1`.
- `Ordering` helpers include `is_eq`, `is_ne`, `is_lt`, `is_gt`, `is_le`, `is_ge`, `reverse`, `then`, and `then_with`.
- `Reverse<T>` wraps a key and reverses its `PartialOrd`/`Ord` behavior.
- `Ord` provides `cmp`, default `max`, `min`, and `clamp`.
- `PartialOrd<Rhs>` provides `partial_cmp`, default relational operators, and hidden chaining helpers used by lexicographic derived/tuple comparisons.
- Free functions include stable `min`, `min_by`, `min_by_key`, `max`, `max_by`, `max_by_key`, and unstable `minmax`, `minmax_by`, `minmax_by_key`.
- Hidden derive helpers include `AssertParamIsEq<T>` and compiler built-in derive macros for the four comparison traits.

## Control Flow

Operator syntax lowers into the relevant trait methods. `PartialEq::ne` negates `eq` by default. `PartialOrd` default relational methods call `partial_cmp` once and test the resulting `Ordering`; the hidden chaining helpers return `ControlFlow::Continue` for equality and `Break(bool)` at the first decisive field.

`Ordering` helper methods use the raw discriminant to implement cheap predicates, `reverse` swaps less/greater, and `then`/`then_with` implement lexicographic chaining. `Reverse<T>` delegates comparisons to the wrapped values in reversed operand order. `min` and `max` delegate to `Ord` methods and intentionally differ on ties: `min` keeps the first argument, while `max` keeps the second. The `*_by` and `*_by_key` variants preserve documented tie behavior, and `minmax` returns both values in order.

Primitive impls use direct operators for equality, `three_way_compare` for total-order primitives, explicit handling for floating partial comparisons, and specialized bool ordering. Reference impls delegate through the referenced values, including combinations of shared and mutable references for equality.

## Dependencies

This module imports `crate::marker::{Destruct, PointeeSized}` and `crate::ops::ControlFlow`, and it includes `cmp/bytewise.rs` as a private specialization module re-exporting `BytewiseEq` inside core. Primitive impls use `crate::intrinsics::three_way_compare`, `crate::hint::unreachable_unchecked`, and `crate::panic::const_assert`.

## Integration Points

The traits are core language and compiler integration points through `#[lang]`, `#[rustc_diagnostic_item]`, derive macros, and const-trait gates. Sorting, collection keys, pattern/structural match derivation, tuple comparison, and generic algorithms all depend on the trait laws documented here. `BytewiseEq` is available to other core internals for equality optimizations.

## Risks

Comparison trait laws are logic contracts, not compiler-checked invariants. Inconsistent `PartialEq`, `PartialOrd`, and `Ord` impls can break sorting and collections, though unsafe code must not assume user correctness for memory safety. The `Ordering` discriminants are part of MIR comparison behavior and must remain `-1`, `0`, and `1`. Tie-breaking semantics in `min`/`max` are observable. Float comparisons must preserve `NaN` partial-order behavior. `clamp` must reject invalid ranges, with primitive impls using const-aware assertions.

## Test/Build Signals

Build signals include compiler acceptance of lang items, derive macros, const comparison gates, primitive/reference impl coherence, and bytewise module integration. Doctests cover trait semantics, derive behavior, bad impl examples, ordering helpers, and min/max variants. Runtime tests should cover tie behavior, `NaN` partial comparisons, bool ordering, reference delegation, `Reverse`, `Ordering` chaining, `clamp` panic paths, and unstable `minmax` ordering.
