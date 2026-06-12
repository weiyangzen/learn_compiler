# Research: sources/rust/tests/ui/consts/min_const_fn/min_const_fn_libstd_stability.rs

## Purpose
This UI test targets minimum const fn body/stability rules, using `min_const_fn_libstd_stability` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 68 lines and item counts of fn: 10, mod: 1.

## Important APIs/data structures
- declares function `foo`
- declares function `bar`
- declares function `foo2`
- declares function `bar2`
- declares function `bar3`
- declares function `foo2_gated`
- declares function `bar2_gated`
- declares function `stable_indirect`
- declares function `bar2_gated_exposed`
- declares function `main`
- calls `super::foo2_gated`
- calls `stable::bar2_gated_stable_indirect`

## Control flow
- for-loop lowering in const contexts
- conditional evaluation and branch pruning
- top-level `main` anchors runtime assertions or compiletest reachability
- const functions are evaluated or type-checked for const-call eligibility
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[unstable(feature = "humans",
            reason = "who ever let humans program computers,
            we're apparently really bad at it",
            issue = "none")]`
- crate/item attribute `#[feature(foo, foo2)]`
- crate/item attribute `#[feature(const_async_blocks, staged_api, rustc_attrs)]`
- crate/item attribute `#[stable(feature = "rust1", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_unstable(feature="foo", issue = "none")]`
- crate/item attribute `#[rustc_const_stable(feature = "rust1", since = "1.0.0")]`
- crate/item attribute `#[unstable(feature = "foo2", issue = "none")]`
- crate/item attribute `#[rustc_const_unstable(feature = "foo2", issue = "none")]`
- compiletest directive `edition: 2018`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 7 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- directives: `edition: 2018`
- inline diagnostic annotations: `7`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
