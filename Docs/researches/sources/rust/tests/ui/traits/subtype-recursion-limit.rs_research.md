# Research: sources/rust/tests/ui/traits/subtype-recursion-limit.rs

## Purpose

`sources/rust/tests/ui/traits/subtype-recursion-limit.rs` is a Rust compiler UI test covering overflow and recursion limits. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Variant of #117151 when the overflow comes entirely from subtype predicates.; Give x and y completely unconstrained types. Using a function call.

## Important APIs and Data Structures

Constants: `_`. Functions: `main`. Imports reference `std::ptr`. Crate/item attributes include `#![allow(unreachable_code)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::ptr`.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/subtype-recursion-limit.rs`: compile-fail UI test with 1 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
