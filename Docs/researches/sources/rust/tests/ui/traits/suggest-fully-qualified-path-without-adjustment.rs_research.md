# Research: sources/rust/tests/ui/traits/suggest-fully-qualified-path-without-adjustment.rs

## Purpose

`sources/rust/tests/ui/traits/suggest-fully-qualified-path-without-adjustment.rs` is a Rust compiler UI test covering diagnostic suggestions. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code.

## Important APIs and Data Structures

Traits: `Method`, `MethodRef`. Structs: `Thing`, `DerefsTo`. Type aliases: `Target`, `annotations`. Functions: `method`, `mut_method`, `by_self`, `deref`, `deref_mut`, `main`. Impl targets: `Method<i32> for Thing`, `Method<u32> for Thing`, `MethodRef<i32> for &Thing`, `MethodRef<u32> for &Thing`, `Deref for DerefsTo<T>`, `DerefMut for DerefsTo<T>`. Imports reference `std::ops::{Deref, DerefMut}`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `method`, `mut_method`, `by_self`, `deref`, `deref_mut` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Method<i32> for Thing`, `Method<u32> for Thing`, `MethodRef<i32> for &Thing`, `MethodRef<u32> for &Thing`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::ops::{Deref, DerefMut}`.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/suggest-fully-qualified-path-without-adjustment.rs`: compile-fail UI test with 11 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
