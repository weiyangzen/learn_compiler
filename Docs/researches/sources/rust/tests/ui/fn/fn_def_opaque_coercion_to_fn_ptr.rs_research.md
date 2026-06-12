# Research: sources/rust/tests/ui/fn/fn_def_opaque_coercion_to_fn_ptr.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn_def_opaque_coercion_to_fn_ptr`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, bar, f, i, j, k, and 2 more; types: F, I, J; attributes: feature(type_alias_impl_trait)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior; inline diagnostic comments identify the intended failure points

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn_def_opaque_coercion_to_fn_ptr.rs`; paired stderr baseline `sources/rust/tests/ui/fn/fn_def_opaque_coercion_to_fn_ptr.stderr`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct

## Test and Build Signals
expected diagnostics are encoded inline (2 diagnostic marker(s))

Feature attributes under test or enabled for setup: type_alias_impl_trait

Representative diagnostic markers: //~ ERROR: mismatched types
