# Research: sources/rust/tests/ui/parallel-rustc/fn-sig-cycle-ice-153391.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/fn-sig-cycle-ice-153391.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a compile-fail diagnostic test, `fn-sig-cycle-ice-153391.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `compile-flags`, `edition`, and `parallel query scheduling`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `g`, `bar`, and `main`; traits: `A`, and `B`.

Semantic focus terms are `test`, `compile-flags`, `edition`, and `parallel query scheduling`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `expected a type, found a trait`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `edition:2024`, `compile-flags: -Z threads=16`, and `ignore-test (#142063)`; parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors; target filters in compiletest directives must stay aligned with platform support.

## Test/Build Signals

Compiletest directives include `edition:2024`; `compile-flags: -Z threads=16`; `compare-output-by-lines`; `ignore-test (#142063)`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 2 inline diagnostic annotation(s) should continue to match rustc output.
