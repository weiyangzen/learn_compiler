# Research: sources/rust/tests/ui/traits/non_lifetime_binders/normalized-param-env-unconstrained-type-120033.rs

## Purpose

`sources/rust/tests/ui/traits/non_lifetime_binders/normalized-param-env-unconstrained-type-120033.rs` is a Rust compiler UI test covering associated type normalization, non-lifetime binders, const generics/evaluation. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for <https://github.com/rust-lang/rust/issues/120033>. Compiler directives include `compile-flags: --crate-type=lib`.

## Important APIs and Data Structures

Traits: `Foo`. Structs: `Bar`. Type aliases: `Bar`. Functions: `f`. Crate/item attributes include `#![feature(rustc_attrs)]`, `#![feature(non_lifetime_binders)]`, `#![allow(incomplete_features)]`, `#![rustc_no_implicit_bounds]`.

## Control Flow

The test is driven mostly by item collection, well-formedness checking, trait selection, and normalization of item signatures or impl headers. Helper functions such as `f` provide the concrete obligation sites. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Compile flags in the file feed directly into the test harness command line and are part of the regression contract. It is part of the non-lifetime-binders corpus and exercises parser, HIR lowering, and trait-solver handling of higher-ranked type/const binders.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/non_lifetime_binders/normalized-param-env-unconstrained-type-120033.rs`: compile-fail UI test with 3 expected error annotations. Relevant directives: `compile-flags: --crate-type=lib`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
