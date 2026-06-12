# Research: sources/rust/tests/ui/parallel-rustc/generic-const-exprs-deadlock-issue-120757.rs

## Purpose

`sources/rust/tests/ui/parallel-rustc/generic-const-exprs-deadlock-issue-120757.rs` is a Rust UI regression test for query evaluation under parallel rustc. As a compile-fail diagnostic test, `generic-const-exprs-deadlock-issue-120757.rs` preserves the compiler behavior exercised by its syntax, attributes, and expected diagnostics. The source evidence is notable tokens such as `test`, `feature(`, `Vec`, `Option`, and `parallel query scheduling`; inline expected diagnostics for ERROR.

## Important APIs/Data Structures

Named Rust items include functions: `is_scalar`, `size`, `inbounds`, `bget`, `lazy_updim`, `bmap`, and `main`; structs: `LazyUpdim`, and `BMap`; traits: `TensorDimension`, `TensorSize`, `Broadcastable`, `self`, `assert`, and `bound`; consts: `DIM`, `ISSCALAR`, `NEWDIM`, and `OLDDIM`.

Important attributes are `feature(generic_const_exprs)`.

Semantic focus terms are `test`, `feature(`, `Vec`, `Option`, and `parallel query scheduling`.

## Control Flow

Execution enters `main`, then exercises the declarations and expressions in the file in the order written. Expected diagnostics anchor the flow at annotated spans, including `method not compatible with trait`, `unconstrained generic constant`, and `mismatched types`. The resulting compiletest mode is a compile-fail diagnostic test.

## Dependencies

This test depends on parallel rustc query scheduling and cycle/deadlock detection.

## Integration Points

It integrates with `-Z threads` UI coverage for parallel query execution, cycle reporting, and deadlock regressions.

## Risks

Key risks are diagnostic wording or span drift can break the test even when the underlying compiler behavior is still correct; parallel scheduling regressions may be nondeterministic and can appear as hangs rather than stable errors; unstable feature gates may be renamed, stabilized, or removed.

## Test/Build Signals

No compiletest header directives are present, so the file relies on default UI-test behavior and inline diagnostic annotations if any. Useful signals: compiletest should classify this as a compile-fail diagnostic test; 15 inline diagnostic annotation(s) should continue to match rustc output.
