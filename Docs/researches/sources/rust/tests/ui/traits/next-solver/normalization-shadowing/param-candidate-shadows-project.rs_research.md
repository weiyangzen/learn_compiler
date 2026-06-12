# Research: sources/rust/tests/ui/traits/next-solver/normalization-shadowing/param-candidate-shadows-project.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/normalization-shadowing/param-candidate-shadows-project.rs` is a Rust compiler UI test covering next-generation trait solver, associated type normalization. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Unlike the classic solver, the new solver previously projected; `<T as Foo>::Assoc = _` down to `i32` even though there's a param-env. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Traits: `Foo`, `Bar`. Type aliases: `Assoc`, `mismatch`. Functions: `require_bar`, `foo`, `main`. Impl targets: `Foo for T`, `Bar for T where T: Foo<Assoc = i32>`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `require_bar`, `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Foo for T`, `Bar for T where T: Foo<Assoc = i32>`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/normalization-shadowing/param-candidate-shadows-project.rs`: compile-fail UI test with 1 expected error annotations. Relevant directives: `compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
