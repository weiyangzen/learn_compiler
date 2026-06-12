# Research: sources/rust/tests/ui/traits/normalize/unconstrained-projection-normalization-2.rs

## Purpose

`sources/rust/tests/ui/traits/normalize/unconstrained-projection-normalization-2.rs` is a Rust compiler UI test covering associated type normalization, const generics/evaluation. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Make sure we don't ICE in `normalize_erasing_regions` when normalizing; an associated type in an impl with unconstrained non-lifetime params..

## Important APIs and Data Structures

Traits: `Every`. Structs: `Thing`. Type aliases: `in`, `Assoc`, `parameter`. Functions: `foo`, `main`. Impl targets: `Every for Thing`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Every for Thing`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/normalize/unconstrained-projection-normalization-2.rs`: compile-fail UI test with 2 expected error annotations. Relevant directives: `revisions: current next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[next] compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
