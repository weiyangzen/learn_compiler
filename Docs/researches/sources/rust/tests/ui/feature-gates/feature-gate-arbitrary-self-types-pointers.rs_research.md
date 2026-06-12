# Research: sources/rust/tests/ui/feature-gates/feature-gate-arbitrary-self-types-pointers.rs

## Purpose
This UI test verifies that the `arbitrary_self_types_pointers` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Bar; traits: Foo; impls: Foo for Bar, Bar; functions: foo, bar, main; attributes: cfg_attr(feature, feature(arbitrary_self_types))

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-arbitrary-self-types-pointers.rs`; revision matrix default feature

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Notable harness directives: //@ revisions: default feature

Representative diagnostic markers: //~ ERROR `*const Self` cannot be used as the type of `self`; //~ ERROR `*const Bar` cannot be used as the type of `self`; //~ ERROR `*mut Bar` cannot be used as the type of `self`
