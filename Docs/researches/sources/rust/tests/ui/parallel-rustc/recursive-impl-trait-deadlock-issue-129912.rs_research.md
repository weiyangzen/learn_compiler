# Research: sources/rust/tests/ui/parallel-rustc/recursive-impl-trait-deadlock-issue-129912.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/recursive-impl-trait-deadlock-issue-129912.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a compile-fail diagnostic test, `recursive-impl-trait-deadlock-issue-129912.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `feature(`, `allow(`, `Option`, and `parallel query scheduling`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `option`, `tuple`, `array`, `ptr`, `fn_ptr`, `closure_capture`, `closure_ref_capture`, `closure_sig`, `generator_sig`, and `generator_capture`; structs: `or`.

Important attributes are `feature(generators)`, `allow(unconditional_recursion)`, and `coroutine`.

Semantic focus terms are `test`, `feature(`, `allow(`, `Option`, and `parallel query scheduling`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `option`, `tuple`, `array`, `ptr`, `fn_ptr`, and `closure_capture` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `feature has been removed`, `expected value, found trait `Sized``, and `expected function, tuple struct or tuple variant, found trait `Sized``. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 17 inline diagnostic annotation(s) should continue to match rustc output.
