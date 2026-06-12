# Research: sources/rust/tests/ui/parallel-rustc/recursive-type-with-transmutability-issue-120759.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/recursive-type-with-transmutability-issue-120759.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a compile-fail diagnostic test, `recursive-type-with-transmutability-issue-120759.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `repr(C`, `test`, `feature(`, and `parallel query scheduling`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `is_maybe_transmutable`, and `should_pad_explicitly_packed_field`; structs: `Context`, and `ExplicitlyPadded`; mods: `assert`.

Important attributes are `crate_type = "lib"`, `feature(transmutability)`, and `repr(C)`.

Imports include `std::mem::{Assume, BikeshedIntrinsicFrom}`.

Semantic focus terms are `repr(C`, `test`, `feature(`, and `parallel query scheduling`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `is_maybe_transmutable`, and `should_pad_explicitly_packed_field` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `unresolved import `std::mem::BikeshedIntrinsicFrom``, ``self` parameter is only allowed in associated functions`, and `cannot find type `CPU` in this scope`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on standard or crate imports `std::mem::{Assume, BikeshedIntrinsicFrom}`; parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 4 inline diagnostic annotation(s) should continue to match rustc output.
