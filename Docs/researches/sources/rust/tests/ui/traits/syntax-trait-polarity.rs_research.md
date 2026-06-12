# Research: sources/rust/tests/ui/traits/syntax-trait-polarity.rs

## Purpose

`sources/rust/tests/ui/traits/syntax-trait-polarity.rs` is a Rust compiler UI test covering trait checking. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code.

## Important APIs and Data Structures

Traits: `TestTrait`. Structs: `TestType`, `TestType2`. Functions: `main`. Impl targets: `!Send for TestTyp`, `!TestTrait for TestTyp`, `!Send for TestType2<T>`, `!TestTrait for TestType2<T>`. Imports reference `std::marker::Send`. Crate/item attributes include `#![feature(negative_impls)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `!Send for TestTyp`, `!TestTrait for TestTyp`, `!Send for TestType2<T>`, `!TestTrait for TestType2<T>`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::marker::Send`. Feature gates in attributes make this sensitive to nightly-only syntax or unstable compiler behavior.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Unsafe operations or transmutes are present only to force type-system behavior; making them executable without the same compile-time constraints would be risky. Feature-gated syntax may need updates if the language feature is renamed, stabilized, or has its diagnostic surface changed.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/syntax-trait-polarity.rs`: compile-fail UI test with 4 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
