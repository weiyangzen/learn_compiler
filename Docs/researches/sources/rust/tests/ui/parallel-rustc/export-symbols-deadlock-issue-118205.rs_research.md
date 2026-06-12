# Research: sources/rust/tests/ui/parallel-rustc/export-symbols-deadlock-issue-118205.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/export-symbols-deadlock-issue-118205.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a build-pass compilation test, `export-symbols-deadlock-issue-118205.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `compile-flags`, `build-pass`, and `parallel query scheduling`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `verify_same`, `verify_same2`, and `main`; statics: `GLOBAL`, `GLOBAL0`, `GLOBAL2`, and `isize`.

Semantic focus terms are `test`, `compile-flags`, `build-pass`, and `parallel query scheduling`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a build-pass compilation test.

## Dependencies

This test depends on harness configuration `compile-flags: -Z threads=16`; parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors.

## Test/Build Signals

Compiletest directives include `compile-flags: -Z threads=16`; `build-pass`; `compare-output-by-lines`. Useful signals: compiletest should classify this as a build-pass compilation test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode.
