# Research: sources/rust/tests/ui/traits/non_lifetime_binders/diagnostic-hir-wf-check.rs

## Purpose

`sources/rust/tests/ui/traits/non_lifetime_binders/diagnostic-hir-wf-check.rs` is a Rust compiler UI test covering non-lifetime binders, diagnostic suggestions. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Make sure not to construct predicates with escaping bound vars in `diagnostic_hir_wf_check`.; Regression test for <https://github.com/rust-lang/rust/issues/139330>..

## Important APIs and Data Structures

Traits: `A`, `B`, `bound`. Structs: `W`. Functions: `b`, `main`. Impl targets: `A<T> for ()`. Imports reference `std::marker::PointeeSized`. Crate/item attributes include `#![feature(sized_hierarchy)]`, `#![feature(non_lifetime_binders)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `b` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `A<T> for ()`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::marker::PointeeSized`. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. It is part of the non-lifetime-binders corpus and exercises parser, HIR lowering, and trait-solver handling of higher-ranked type/const binders.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/non_lifetime_binders/diagnostic-hir-wf-check.rs`: compile-fail UI test with 3 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
