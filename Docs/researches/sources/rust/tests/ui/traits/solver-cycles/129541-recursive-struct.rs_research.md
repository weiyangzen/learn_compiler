# Research: sources/rust/tests/ui/traits/solver-cycles/129541-recursive-struct.rs

## Purpose

`sources/rust/tests/ui/traits/solver-cycles/129541-recursive-struct.rs` is a Rust compiler UI test covering cycle handling. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Regression test for #129541.

## Important APIs and Data Structures

Traits: `Bound`, `Normalize`. Structs: `tail`, `Hello`. Type aliases: `Assoc`. Functions: `main`. Impl targets: `Normalize for T`, `Normalize for [T]`, `Bound for Hello`. Crate/item attributes include `#[cfg(any(multiple_curr, multiple_next))]`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Normalize for T`, `Normalize for [T]`, `Bound for Hello`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked. Revision directives (`revisions: unique_curr unique_next multiple_curr multiple_next`) cause the same source to be compiled under multiple configurations.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/solver-cycles/129541-recursive-struct.rs`: compile-fail UI test with 1 expected error annotations. Relevant directives: `revisions: unique_curr unique_next multiple_curr multiple_next`; `ignore-compare-mode-next-solver (explicit revisions)`; `[unique_next] compile-flags: -Znext-solver`; `[multiple_next] compile-flags: -Znext-solver`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
