# Research: sources/rust/tests/ui/parallel-rustc/undefined-function-issue-120760.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/undefined-function-issue-120760.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a compile-fail diagnostic test, `undefined-function-issue-120760.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `compile-flags`, `edition`, `Pin`, `Box`, and `Result`; inline expected diagnostics for ERROR; compiletest metadata.

## Important APIs/Data Structures

Named Rust items include functions: `main`, `f`, `execute`, and `save`; structs: `InMemoryStorage`, `User`, and `SaveUser`; traits: `Storage`, `StorageRequestReturnType`, and `StorageRequest`.

Semantic focus terms are `test`, `compile-flags`, `edition`, `Pin`, `Box`, `Result`, and `parallel query scheduling`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `cannot find function `run` in this scope`, `use of undeclared lifetime name `'a``, and `struct `User<'_>` has no field named `dep``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on harness configuration `compile-flags: -Z threads=45`, and `edition: 2021`; parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors.

## Test/Build Signals

Compiletest directives include `compile-flags: -Z threads=45`; `edition: 2021`; `compare-output-by-lines`. Useful signals: compiletest should classify this as a compile-fail diagnostic test; the header directives must be preserved because they set flags, revisions, target filters, auxiliary crates, or run mode; 4 inline diagnostic annotation(s) should continue to match rustc output.
