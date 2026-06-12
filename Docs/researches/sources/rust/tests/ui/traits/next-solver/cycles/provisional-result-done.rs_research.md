# Research: sources/rust/tests/ui/traits/next-solver/cycles/provisional-result-done.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/cycles/provisional-result-done.rs` is a Rust compiler UI test covering next-generation trait solver, cycle handling. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: This tests checks that we update results in the provisional cache when; we pop a goal from the stack.. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Traits: `Coinductive`, `ConstrainInfer`. Structs: `Foo`, `Bar`. Functions: `impls`, `constrain`, `main`. Impl targets: `Coinductive for Foo<T>`, `Coinductive for Bar<T>`, `ConstrainInfer for Bar<u8>`, `ConstrainInfer for Foo<u16>`. Crate/item attributes include `#![feature(auto_traits)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `impls`, `constrain` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Coinductive for Foo<T>`, `Coinductive for Bar<T>`, `ConstrainInfer for Bar<u8>`, `ConstrainInfer for Foo<u16>`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/cycles/provisional-result-done.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `compile-flags: -Znext-solver`; `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
