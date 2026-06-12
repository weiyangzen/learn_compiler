# Research: sources/rust/tests/ui/traits/object/with-self-in-projection-output-bad.rs

## Purpose

`sources/rust/tests/ui/traits/object/with-self-in-projection-output-bad.rs` is a Rust compiler UI test covering trait object semantics. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for #56288. Checks that if a supertrait defines an associated type; projection that references `Self`, then that associated type must still be explicitly.

## Important APIs and Data Structures

Traits: `Base`, `Helper`, `ConstI32`, `NormalizableHelper`. Type aliases: `must`, `Output`, `Target`, `Out`, `if`. Functions: `main`. Impl targets: `Base for u32`, `Helper for u32`, `ConstI32 for T`, `NormalizableHelper for u32`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Base for u32`, `Helper for u32`, `ConstI32 for T`, `NormalizableHelper for u32`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/object/with-self-in-projection-output-bad.rs`: compile-fail UI test with 2 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
