# Research: sources/rust/tests/ui/traits/struct-negative-sync-impl.rs

## Purpose

`sources/rust/tests/ui/traits/struct-negative-sync-impl.rs` is a Rust compiler UI test covering auto traits. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: ! Test negative Sync implementation on structs.; ! Uses the unstable `negative_impls` feature to explicitly opt-out of Sync..

## Important APIs and Data Structures

Structs: `NotSync`. Functions: `requires_sync`, `main`. Impl targets: `!Sync for NotSync`. Imports reference `std::marker::Sync`. Crate/item attributes include `#![feature(negative_impls)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `requires_sync` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `!Sync for NotSync`. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::marker::Sync`. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/struct-negative-sync-impl.rs`: compile-fail UI test with 1 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
