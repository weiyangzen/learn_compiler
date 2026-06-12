# Research: sources/rust/tests/ui/traits/next-solver/normalize-capture-place-151579.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/normalize-capture-place-151579.rs` is a Rust compiler UI test covering next-generation trait solver, associated type normalization. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for #151579. Compiler directives include `compile-flags: -Znext-solver=globally`.

## Important APIs and Data Structures

Traits: `Trait`. Structs: `Dummy`, `SyncPointer`. Type aliases: `Assoc`. Functions: `test_assoc_capture`, `main`. Impl targets: `Trait for Dummy`, `Sync for SyncPoint`. Crate/item attributes include `#![deny(rust_2021_incompatible_closure_captures)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `test_assoc_capture` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Trait for Dummy`, `Sync for SyncPoint`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Unsafe operations or transmutes are present only to force type-system behavior; making them executable without the same compile-time constraints would be risky.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/normalize-capture-place-151579.rs`: compile-fail UI test with 1 expected error annotations. Relevant directives: `compile-flags: -Znext-solver=globally`; `edition:2018`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
