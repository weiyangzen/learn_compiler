# Research: sources/rust/tests/ui/traits/solver-cycles/100347-recursive-enum-cow-slice.rs

## Purpose

`sources/rust/tests/ui/traits/solver-cycles/100347-recursive-enum-cow-slice.rs` is a Rust compiler UI test covering cycle handling. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code.

## Important APIs and Data Structures

Enums: `Test`. Functions: `main`. Imports reference `std::borrow::Cow`. Crate/item attributes include `#[derive(Clone)]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::borrow::Cow`.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/solver-cycles/100347-recursive-enum-cow-slice.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `check-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
