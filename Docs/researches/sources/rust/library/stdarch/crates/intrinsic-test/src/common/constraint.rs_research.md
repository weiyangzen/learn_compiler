# Research: sources/rust/library/stdarch/crates/intrinsic-test/src/common/constraint.rs

## Purpose

`common/constraint.rs` models allowed values for immediate or const-generic intrinsic arguments.

## Important APIs/Data Structures

The central enum is `Constraint` with variants `Equal(i64)`, `Range(Range<i64>)`, and `Set(Vec<i64>)`. `Constraint::iter` returns an iterator over the allowed values.

## Control Flow

`iter` normalizes all variants to a chain-compatible iterator: a single one-element range for `Equal`, a cloned range for `Range`, and copied vector items for `Set`.

## Dependencies

Dependencies are `serde::Deserialize` and `std::ops::Range`.

## Integration Points

Constraints are attached to `Argument` values by ARM and x86 parsers, then consumed by `Intrinsic::iter_specializations` and C/Rust code generators to enumerate immediate specializations.

## Risks

Risks include large ranges causing combinatorial test generation, signed `i64` not representing every possible immediate domain, and range end semantics needing care when mapped from external metadata.

## Test/Build Signals

Build/test signals are generated wrapper/test functions for immediate-argument intrinsics and correct expansion of equal, range, and discrete-set cases.
