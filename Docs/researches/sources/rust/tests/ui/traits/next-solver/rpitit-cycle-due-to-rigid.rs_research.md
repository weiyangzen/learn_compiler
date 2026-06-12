# Research: sources/rust/tests/ui/traits/next-solver/rpitit-cycle-due-to-rigid.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/rpitit-cycle-due-to-rigid.rs` is a Rust compiler UI test covering next-generation trait solver, cycle handling. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Ensure we don't end up in a query cycle due to trying to assemble an impl candidate; for an RPITIT normalizes-to goal, even though that impl candidate would *necessarily*. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Traits: `ReactiveFunction`, `AttributeValue`. Type aliases: `Output`. Functions: `invoke`, `resolve`, `main`. Impl targets: `AttributeValue for F`. Imports reference `std::future::Future`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `invoke`, `resolve` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `AttributeValue for F`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::future::Future`. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/rpitit-cycle-due-to-rigid.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `compile-flags: -Znext-solver`; `check-pass`; `edition: 2024`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
