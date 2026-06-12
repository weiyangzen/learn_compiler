# Research: sources/rust/tests/ui/feature-gates/feature-gate-dispatch-from-dyn-missing-impl.rs

## Purpose
This UI test verifies that the `arbitrary_self_types` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Ptr; traits: Trait; impls: Deref for Ptr<T>, + ?Sized, U: ?Sized> CoerceUnsized<Ptr<U>> for Ptr<T>, Trait for i32; functions: deref, ptr, main; types: Target; attributes: feature(arbitrary_self_types, unsize, coerce_unsized)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::{     marker::Unsize,     ops::{CoerceUnsized, Deref}, }; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-dispatch-from-dyn-missing-impl.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-dispatch-from-dyn-missing-impl.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Feature attributes under test or enabled for setup: arbitrary_self_types, unsize, coerce_unsized

Representative diagnostic markers: //~^ ERROR the trait `Trait` is not dyn compatible
