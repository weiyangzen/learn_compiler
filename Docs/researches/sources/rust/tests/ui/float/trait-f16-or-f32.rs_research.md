# Research: sources/rust/tests/ui/float/trait-f16-or-f32.rs

## Purpose
This UI test targets floating-point type, conversion, const-eval, or target-capability behavior in `trait-f16-or-f32`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
traits: Trait; impls: Trait for f16, Trait for f32; functions: foo, main; attributes: feature(f16)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/float/trait-f16-or-f32.rs`; paired stderr baseline `sources/rust/tests/ui/float/trait-f16-or-f32.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (1 diagnostic marker(s))

Notable harness directives: //@ check-fail

Feature attributes under test or enabled for setup: f16

Representative diagnostic markers: //~ ERROR the trait bound `f64: Trait` is not satisfied
