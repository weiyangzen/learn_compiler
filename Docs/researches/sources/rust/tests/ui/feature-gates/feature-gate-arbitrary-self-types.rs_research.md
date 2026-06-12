# Research: sources/rust/tests/ui/feature-gates/feature-gate-arbitrary-self-types.rs

## Purpose
This UI test verifies that the `arbitrary_self_types` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Ptr, Bar; traits: Foo; impls: Deref for Ptr<T>, Foo for Bar, Bar; functions: deref, foo, bar, main; types: Target

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::{     ops::Deref, }; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-arbitrary-self-types.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-arbitrary-self-types.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR `Ptr<Self>` cannot be used as the type of `self` without; //~ ERROR `Ptr<Bar>` cannot be used as the type of `self` without; //~ ERROR `Box<Ptr<Bar>>` cannot be used as the
