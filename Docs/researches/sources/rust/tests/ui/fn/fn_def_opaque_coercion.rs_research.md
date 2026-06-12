# Research: sources/rust/tests/ui/fn/fn_def_opaque_coercion.rs

## Purpose
This UI test targets function signature, function item, function pointer, or call diagnostics in `fn_def_opaque_coercion`, using a small Rust crate to pin the intended compiler behavior.

## Important APIs and Data Structures
functions: foo, f, g, h, i, j, and 3 more; types: F, G, H, I, J; attributes: feature(type_alias_impl_trait)

## Control Flow
`main` is the harness entry point and sequences the local calls or declarations needed to trigger the assertion; macro expansion is part of the exercised flow; pattern matching participates in the checked behavior

## Dependencies
self-contained UI test crate with no explicit external crate dependency

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/fn/fn_def_opaque_coercion.rs`

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate

## Test and Build Signals
check-pass compile success is expected

Notable harness directives: //@check-pass

Feature attributes under test or enabled for setup: type_alias_impl_trait
