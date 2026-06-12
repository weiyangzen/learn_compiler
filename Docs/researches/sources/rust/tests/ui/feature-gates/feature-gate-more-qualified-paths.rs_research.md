# Research: sources/rust/tests/ui/feature-gates/feature-gate-more-qualified-paths.rs

## Purpose
This UI test verifies that the `more_qualified_paths` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: StructStruct, Foo; enums: E; traits: A; impls: A for Foo; functions: main; types: Assoc

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-more-qualified-paths.rs`; paired stderr baseline `sources/rust/tests/ui/feature-gates/feature-gate-more-qualified-paths.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (3 diagnostic marker(s))

Representative diagnostic markers: //~^ ERROR usage of qualified paths in this context is experimental
