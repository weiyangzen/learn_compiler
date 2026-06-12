# Research: sources/rust/tests/ui/parallel-rustc/read-stolen-value-issue-111520.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/read-stolen-value-issue-111520.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a run-pass execution test, `read-stolen-value-issue-111520.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `compile-flags`, `run-pass`, `extern "C"`, and `parallel query scheduling`; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `get`, and `main`; structs: `Sched`.

Important attributes are `repr(transparent)`.

Semantic focus terms are `test`, `compile-flags`, `run-pass`, `extern "C"`, and `parallel query scheduling`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. The resulting compiletest mode is a run-pass execution test.

## Dependencies

This test depends on harness configuration `compile-flags: -Z threads=16`; parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions. Because this is executed by compiletest, runtime stdout/stderr, exit status, and panic behavior are also integration points.

## Risks

Key risks are parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors.

## Test/Build Signals

Compiletest directives include `compile-flags: -Z threads=16`; `run-pass`; `compare-output-by-lines`. Useful signals: compiletest should classify this as a run-pass execution test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; runtime exit status and stderr/stdout behavior are validation signals.
