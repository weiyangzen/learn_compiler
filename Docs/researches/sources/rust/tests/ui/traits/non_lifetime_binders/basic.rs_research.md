# Research: sources/rust/tests/ui/traits/non_lifetime_binders/basic.rs

## Purpose

`sources/rust/tests/ui/traits/non_lifetime_binders/basic.rs` is a Rust compiler UI test covering non-lifetime binders. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Basic test that show's we can successfully typeck a `for<T>` where clause..

## Important APIs and Data Structures

Traits: `Trait`. Functions: `foo`, `main`. Impl targets: `Trait for T`. Imports reference `std::marker::PointeeSized`. Crate/item attributes include `#![feature(sized_hierarchy)]`, `#![feature(non_lifetime_binders)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Trait for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::marker::PointeeSized`. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. It is part of the non-lifetime-binders corpus and exercises parser, HIR lowering, and trait-solver handling of higher-ranked type/const binders.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/non_lifetime_binders/basic.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
