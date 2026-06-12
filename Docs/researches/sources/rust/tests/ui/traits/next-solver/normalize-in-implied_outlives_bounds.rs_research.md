# Research: sources/rust/tests/ui/traits/next-solver/normalize-in-implied_outlives_bounds.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/normalize-in-implied_outlives_bounds.rs` is a Rust compiler UI test covering next-generation trait solver, associated type normalization. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Minimized example from `rustc_type_ir` that demonstrates a missing deep normalization; in the new solver when computing the implies outlives bounds of an impl.. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Traits: `Delegate`, `SolverDelegate`. Structs: `SearchGraph`, `SearchGraphDelegate`, `EvalCtxt`. Type aliases: `Cx`, `Interner`. Functions: `main`. Impl targets: `Delegate for SearchGraphDelegate<D>`. Imports reference `std::marker::PhantomData`, `std::ops::Deref`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Delegate for SearchGraphDelegate<D>`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::marker::PhantomData`, `std::ops::Deref`. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/normalize-in-implied_outlives_bounds.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`; `compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
