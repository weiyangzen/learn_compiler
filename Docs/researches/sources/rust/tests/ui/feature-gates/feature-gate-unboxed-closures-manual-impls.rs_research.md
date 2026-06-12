# Research: sources/rust/tests/ui/feature-gates/feature-gate-unboxed-closures-manual-impls.rs

## Purpose
This UI test verifies that the `fn_traits` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Foo, Foo1, Bar, Baz; impls: Fn<()> for Foo, FnOnce() for Foo1, FnMut<()> for Bar, FnOnce<()> for Baz; functions: call, call_once, call_mut, main; attributes: feature(fn_traits)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-unboxed-closures-manual-impls.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-unboxed-closures-manual-impls.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario

## Test and Build Signals
expected diagnostics are encoded inline (18 diagnostic marker(s))

Feature attributes under test or enabled for setup: fn_traits

Representative diagnostic markers: //~^ ERROR the precise format of `Fn`-family traits' type parameters is subject to change; //~| ERROR manual implementations of `Fn` are experimental; //~| ERROR expected a `FnMut()` closure, found `Foo`; //~^ ERROR "rust-call" ABI is experimental and subject to change; //~| ERROR `call` has an incompatible type for trait; //~^ ERROR associated item constraints are not allowed here; plus 5 more
