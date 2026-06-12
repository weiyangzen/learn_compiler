# Research: sources/rust/tests/ui/feature-gates/feature-gate-rustdoc_internals.rs

## Purpose
This UI test verifies that the `rustdoc_internals` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: Wrap; traits: Mine; impls: Mine for (T,); functions: main; attributes: doc(keyword = "match"), doc(attribute = "repr"), doc(fake_variadic), doc(search_unbox)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-rustdoc_internals.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-rustdoc_internals.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (4 diagnostic marker(s))

Representative diagnostic markers: //~ ERROR: `#[doc(keyword)]` is meant for internal use only; //~ ERROR: `#[doc(attribute)]` is meant for internal use only; //~ ERROR: `#[doc(fake_variadic)]` is meant for internal use only; //~ ERROR: `#[doc(search_unbox)]` is meant for internal use only
