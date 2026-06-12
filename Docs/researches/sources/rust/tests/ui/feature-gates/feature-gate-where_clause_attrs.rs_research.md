# Research: sources/rust/tests/ui/feature-gates/feature-gate-where_clause_attrs.rs

## Purpose
This UI test verifies that the `where_clause_attrs` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: C; enums: E; unions: D; traits: TraitA, TraitB, TraitAA, TraitBB, TraitAll, TraitAny, and 3 more; impls: A<T> for T, C<T> where; functions: foo, new; types: B; attributes: cfg(a), cfg(b), cfg_attr(a, cfg(a)), cfg_attr(b, cfg(b)), cfg(true), cfg(false), cfg_attr(true, cfg(true)), cfg_attr(false, cfg(false))

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
imports std::marker::PhantomData; standard library APIs

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-where_clause_attrs.rs`; revision matrix a b

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
expected diagnostics are encoded inline (88 diagnostic marker(s))

Notable harness directives: //@ revisions: a b

Representative diagnostic markers: //~ ERROR attributes in `where` clause are unstable
