# Research: sources/rust/tests/ui/traits/next-solver/diagnostics/dont-pick-fnptr-bound-as-leaf.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/diagnostics/dont-pick-fnptr-bound-as-leaf.rs` is a Rust compiler UI test covering next-generation trait solver, diagnostic quality, diagnostic suggestions. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: When emitting an error for `Foo: Trait` not holding we attempt to find a nested goal; to give as the reason why the bound does not hold. This test checks that we do not.

## Important APIs and Data Structures

Traits: `Trait`, `bound`. Structs: `Foo`. Functions: `requires_trait`, `main`. Impl targets: `Trait for T`. Imports reference `std::marker::FnPtr`. Crate/item attributes include `#![feature(fn_ptr_trait)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `requires_trait` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Trait for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::marker::FnPtr`. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: current next`) cause the same source to be compiled under multiple configurations. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/diagnostics/dont-pick-fnptr-bound-as-leaf.rs`: compile-fail UI test with 1 expected error annotations, 4 note annotations, 1 help annotations. Relevant directives: `revisions: current next`; `[next] compile-flags: -Znext-solver`; `ignore-compare-mode-next-solver (explicit revisions)`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
