# Research: sources/rust/tests/ui/traits/nightly-only-unstable.rs

## Purpose

`sources/rust/tests/ui/traits/nightly-only-unstable.rs` is a Rust compiler UI test covering trait checking. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for <https://github.com/rust-lang/rust/issues/152692>.; When building a crate with `-Zforce-unstable-if-unmarked` (e.g. the compiler or stdlib),.

## Important APIs and Data Structures

Traits: `is`, `that`, `LocalTrait`, `bound`. Functions: `use_local_trait`, `use_foreign_trait`, `main`. Crate/item attributes include `#![feature(rustc_private)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `use_local_trait`, `use_foreign_trait` provide the concrete obligation sites. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: normal force`) cause the same source to be compiled under multiple configurations.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/nightly-only-unstable.rs`: compile-fail UI test with 2 expected error annotations, 6 note annotations. Relevant directives: `revisions: normal force`; `edition: 2024`; `aux-crate: force_unstable=force_unstable.rs`; `[force] compile-flags: -Zforce-unstable-if-unmarked`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
