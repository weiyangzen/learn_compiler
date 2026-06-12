# Research: sources/rust/tests/ui/traits/next-solver/overflow/coherence-alias-hang-with-region.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/overflow/coherence-alias-hang-with-region.rs` is a Rust compiler UI test covering next-generation trait solver, overflow and recursion limits, coherence. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for nalgebra hang <https://github.com/rust-lang/rust/issues/130056>.. Compiler directives include `compile-flags: -Znext-solver=coherence`.

## Important APIs and Data Structures

Traits: `NotImplemented`, `Trait`, `Overlap`. Structs: `W`. Type aliases: `Id`, `Assoc`. Constants: `T`, `U`. Functions: `main`. Impl targets: `Trait for W<'a, T, T>`, `Overlap<T> for W<'a, T, T>`, `Overlap<T::Assoc> for T`. Crate/item attributes include `#![feature(lazy_type_alias)]`, `#![allow(incomplete_features)]`, `#[cfg(ai)]`, `#[cfg(ia)]`, `#[cfg(ii)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Trait for W<'a, T, T>`, `Overlap<T> for W<'a, T, T>`, `Overlap<T::Assoc> for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: ai ia ii`) cause the same source to be compiled under multiple configurations. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/overflow/coherence-alias-hang-with-region.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`; `revisions: ai ia ii`; `compile-flags: -Znext-solver=coherence`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
