# Research: sources/rust/tests/ui/traits/next-solver/global-cache-and-parallel-frontend.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/global-cache-and-parallel-frontend.rs` is a Rust compiler UI test covering next-generation trait solver. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: original issue: https://github.com/rust-lang/rust/issues/129112; Previously, the "next" solver asserted that each successful solution is only obtained once.. Compiler directives include `compile-flags: -Zthreads=16`.

## Important APIs and Data Structures

Structs: `Struct`. Functions: `eq`, `main`. Impl targets: `PartialEq<U> for Struct<T>`. Crate/item attributes include `#[derive(Clone, Eq)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `eq` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `PartialEq<U> for Struct<T>`. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/global-cache-and-parallel-frontend.rs`: compile-fail UI test with 1 expected error annotations. Relevant directives: `compile-flags: -Zthreads=16`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
