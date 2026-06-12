# Research: sources/rust/tests/ui/traits/trait-impl-self-mismatch.rs

## Purpose

`sources/rust/tests/ui/traits/trait-impl-self-mismatch.rs` is a Rust compiler UI test covering trait checking. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: ! Ensure that a trait method implemented with the wrong signature; ! correctly triggers a compile error and not an ICE.. Compiler directives include `compile-flags: -Zvalidate-mir -Zinline-mir -Zinline-mir-threshold=300`.

## Important APIs and Data Structures

Traits: `method`, `Bar`. Functions: `bar`, `main`. Impl targets: `Bar for T`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `bar` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Bar for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/trait-impl-self-mismatch.rs`: compile-fail UI test with 1 expected error annotations. Relevant directives: `compile-flags: -Zvalidate-mir -Zinline-mir -Zinline-mir-threshold=300`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
