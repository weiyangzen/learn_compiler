# Research: sources/rust/tests/ui/traits/trait-upcasting/alias-where-clause-isnt-supertrait.rs

## Purpose

`sources/rust/tests/ui/traits/trait-upcasting/alias-where-clause-isnt-supertrait.rs` is a Rust compiler UI test covering trait-object upcasting, trait object semantics. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Although we *elaborate* `T: Alias` to `i32: B`, we should; not consider `B` to be a supertrait of the type..

## Important APIs and Data Structures

Traits: `Alias`, `A`, `B`, `C`. Functions: `test`, `main`. Impl targets: `A for ()`, `C for ()`, `B for i32`. Crate/item attributes include `#![feature(trait_alias)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `test` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `A for ()`, `C for ()`, `B for i32`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. It is part of the trait-upcasting corpus and checks vtable coercion, object-safety, or diagnostic behavior at trait-object coercion sites.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/trait-upcasting/alias-where-clause-isnt-supertrait.rs`: compile-fail UI test with 1 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
