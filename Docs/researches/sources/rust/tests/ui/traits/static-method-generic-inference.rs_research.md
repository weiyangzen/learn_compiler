# Research: sources/rust/tests/ui/traits/static-method-generic-inference.rs

## Purpose

`sources/rust/tests/ui/traits/static-method-generic-inference.rs` is a Rust compiler UI test covering method lookup. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Issue #3902. We are (at least currently) unable to infer `Self`; based on `T`, even though there is only a single impl, because of.

## Important APIs and Data Structures

Traits: `HasNew`. Structs: `Foo`. Functions: `new`, `dummy`, `foo`, `main`. Impl targets: `HasNew<Foo> for Foo`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `new`, `dummy`, `foo` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `HasNew<Foo> for Foo`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/static-method-generic-inference.rs`: compile-fail UI test with 1 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
