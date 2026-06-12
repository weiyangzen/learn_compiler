# Research: sources/rust/tests/ui/parallel-rustc/infer-unwrap-none-issue-120786.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/infer-unwrap-none-issue-120786.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a compile-fail diagnostic test, `infer-unwrap-none-issue-120786.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, and `parallel query scheduling`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `no_err`, `err`, `arg_pat_closure_err`, `local_pat_closure_err`, `err_first_arg_pat`, `err_second_arg_pat`, `err_mid_arg_pat`, `err_first_local_pat`, `err_second_local_pat`, and `err_mid_local_pat`.

Semantic focus terms are `test`, and `parallel query scheduling`.

## Control Flow

rustc parses and type-checks the top-level item set, with helper functions such as `no_err`, `err`, `arg_pat_closure_err`, `local_pat_closure_err`, `err_first_arg_pat`, and `err_second_arg_pat` supplying the interesting bodies. Expected diagnostics anchor the flow at annotated spans, including `type annotations needed`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 18 inline diagnostic annotation(s) should continue to match rustc output.
