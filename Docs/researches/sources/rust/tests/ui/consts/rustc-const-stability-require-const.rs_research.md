# Research: sources/rust/tests/ui/consts/rustc-const-stability-require-const.rs

## Purpose
This UI test targets const/static evaluation behavior in the Rust UI test suite, using `rustc-const-stability-require-const` to exercise expected diagnostics around constants, statics, promotion, or const functions. It is a focused Rust source file with 58 lines and item counts of fn: 8, impl: 1, struct: 1.

## Important APIs/data structures
- declares `struct Potato`
- declares function `foo`
- declares function `bar`
- declares function `salad`
- declares function `roasted`
- declares function `bar_c`
- declares function `foo_c`
- declares function `foobar`
- declares function `barfoo`
- declares function `barfoo_unmarked`
- declares function `barfoo_unstable`

## Control flow
- const functions are evaluated or type-checked for const-call eligibility
- static initializers exercise allocation, lifetime, and validation rules
- inline `//~` annotations mark the expected diagnostic locations

## Dependencies
- crate/item attribute `#[crate_type = "lib"]`
- crate/item attribute `#[feature(staged_api, rustc_attrs)]`
- crate/item attribute `#[stable(feature = "foo", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_unstable(feature = "const_foo", issue = "none")]`
- crate/item attribute `#[stable(feature = "bar", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_stable(feature = "const_bar", since = "1.0.0")]`
- crate/item attribute `#[stable(feature = "potato", since = "1.0.0")]`
- crate/item attribute `#[stable(feature = "salad", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_unstable(feature = "const_salad", issue = "none")]`
- crate/item attribute `#[stable(feature = "roasted", since = "1.0.0")]`
- crate/item attribute `#[rustc_const_unstable(feature = "const_roasted", issue = "none")]`

## Integration points
- Located in the Rust UI consts test area, so it integrates with compiletest as a regression/diagnostic fixture.
- Inline directives and `//~` annotations are the contract consumed by the UI harness.
- The file should be considered together with the compiler CTFE, const-checking, promotion, pattern, or static-validation path indicated by its constructs, but this report only uses the listed source file.

## Risks
- diagnostic-sensitive test with 8 inline expected-error annotations
- feature-gated or revisioned behavior may shift with language stabilization

## Test/build signals
- no explicit compiletest directive is present; default UI behavior applies
- inline diagnostic annotations: `8`
- expected to fail with the annotated diagnostics
- research generation did not invoke `rustc` or compiletest for this file
