# Research: sources/rust/tests/ui/traits/next-solver/cycles/unproductive-in-coherence.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/cycles/unproductive-in-coherence.rs` is a Rust compiler UI test covering next-generation trait solver, cycle handling, coherence. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: If we treat known inductive cycles as errors, this test compiles; as normalizing `Overflow::Assoc<Overflow>` fails..

## Important APIs and Data Structures

Traits: `Trait`, `Overlap`. Structs: `Overflow`. Type aliases: `Assoc`, `fn`. Functions: `main`. Impl targets: `Trait for Overflo`, `Overlap<T::Assoc<T>, U> for T`, `Overlap<u32, U> for Overflo`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Trait for Overflo`, `Overlap<T::Assoc<T>, U> for T`, `Overlap<u32, U> for Overflo`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/cycles/unproductive-in-coherence.rs`: compile-fail UI test with 1 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
