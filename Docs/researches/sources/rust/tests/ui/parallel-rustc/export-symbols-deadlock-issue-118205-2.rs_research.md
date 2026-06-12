# Research: sources/rust/tests/ui/parallel-rustc/export-symbols-deadlock-issue-118205-2.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/export-symbols-deadlock-issue-118205-2.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a build-pass compilation test, `export-symbols-deadlock-issue-118205-2.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `compile-flags`, `build-pass`, and `parallel query scheduling`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `f`.

Important attributes are `crate_name = "crateresolve1"`, and `crate_type = "lib"`.

Semantic focus terms are `test`, `compile-flags`, `build-pass`, and `parallel query scheduling`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `f` supplying the interesting bodies. The resulting compiletest mode is a build-pass compilation test.

## Dependencies

This test depends on harness configuration `compile-flags:-C extra-filename=-1 -Z threads=16`; parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors.

## Test/Build Signals

Compiletest directives include `compile-flags:-C extra-filename=-1 -Z threads=16`; `no-prefer-dynamic`; `build-pass`; `compare-output-by-lines`. Useful signals: compiletest should classify this as a build-pass compilation test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
