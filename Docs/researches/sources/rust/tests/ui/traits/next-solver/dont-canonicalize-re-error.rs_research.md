# Research: sources/rust/tests/ui/traits/next-solver/dont-canonicalize-re-error.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/dont-canonicalize-re-error.rs` is a Rust compiler UI test covering next-generation trait solver. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Fulfillment in the new solver relies on an invariant to hold: Either; `has_changed` is true, or computing a goal's certainty is idempotent.. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Traits: `Tr`, `Constrain`. Structs: `W`. Functions: `main`. Impl targets: `Tr<'a> for W<A>`, `Tr<'a> for A where A: Constrain<'a>`, `Constrain<'missing> for W<A>`. Crate/item attributes include `#![feature(rustc_attrs)]`, `#![rustc_no_implicit_bounds]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Tr<'a> for W<A>`, `Tr<'a> for A where A: Constrain<'a>`, `Constrain<'missing> for W<A>`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/dont-canonicalize-re-error.rs`: compile-fail UI test with 2 expected error annotations. Relevant directives: `compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
