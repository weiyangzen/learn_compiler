# Research: sources/rust/tests/ui/traits/next-solver/opaques/report-all-unexpected-hidden-errors.rs

## Purpose

`sources/rust/tests/ui/traits/next-solver/opaques/report-all-unexpected-hidden-errors.rs` is a Rust compiler UI test covering next-generation trait solver, opaque type handling. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Just for diagnostics completeness.; This is probably unimportant as we only report one error for such case in HIR typeck.. Compiler directives include `compile-flags: -Znext-solver`.

## Important APIs and Data Structures

Structs: `Invar`. Type aliases: `MultiUse`, `for`. Functions: `mk_invar`, `capture_different_universals_not_on_bounds`, `main`. Crate/item attributes include `#![feature(type_alias_impl_trait)]`, `#[define_opaque(MultiUse)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `mk_invar`, `capture_different_universals_not_on_bounds` provide the concrete obligation sites. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior. As a `next-solver` test it depends on the alternate trait solver path being selected by the in-file compile flags or suite configuration.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the `traits/next-solver` corpus, so it guards behavior specific to the new solver while sharing UI-test conventions with the legacy solver tests.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/next-solver/opaques/report-all-unexpected-hidden-errors.rs`: compile-fail UI test with 3 expected error annotations. Relevant directives: `compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
