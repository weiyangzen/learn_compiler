# Research: sources/rust/tests/ui/parallel-rustc/recursive-trait-fn-sig-issue-142064.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/recursive-trait-fn-sig-issue-142064.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a compile-fail diagnostic test, `recursive-trait-fn-sig-issue-142064.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `compile-flags`, `edition`, and `parallel query scheduling`; inline expected diagnostics for WARN, ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `foo`; traits: `A`, `objects`, and `B`.

Important attributes are `crate_type = "rlib"`.

Semantic focus terms are `test`, `compile-flags`, `edition`, and `parallel query scheduling`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `foo` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `trait objects without an explicit `dyn` are deprecated`, `this is accepted in the current edition`, and `the trait `A` is not dyn compatible`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `compile-flags: -Zthreads=2`; parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors.

## Test/Build Signals

Compiletest directives include `compile-flags: -Zthreads=2`; `compare-output-by-lines`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 10 inline diagnostic annotation(s) should continue to match rustc output.
