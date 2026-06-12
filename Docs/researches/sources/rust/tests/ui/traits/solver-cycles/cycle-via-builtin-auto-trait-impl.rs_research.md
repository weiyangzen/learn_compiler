# Research: sources/rust/tests/ui/traits/solver-cycles/cycle-via-builtin-auto-trait-impl.rs

## Purpose

`sources/rust/tests/ui/traits/solver-cycles/cycle-via-builtin-auto-trait-impl.rs` is a Rust compiler UI test covering cycle handling, auto traits. It is structured as a compile-fail UI test for the trait system/type checker rather than as reusable library code. The source comments call out: A regression test for #111729 checking that we correctly; track recursion depth for obligations returned by confirmation..

## Important APIs and Data Structures

Traits: `Database`, `Query`. Structs: `ParseQuery`, `RootDatabase`, `Runtime`, `SalsaStorage`. Type aliases: `Storage`, `Data`. Functions: `main`. Impl targets: `Database for T`, `Database for RootDatabas`, `Query<DB> for ParseQuery`. Imports reference `std::panic::RefUnwindSafe`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. The impl blocks create candidate selection paths and associated obligations for `Database for T`, `Database for RootDatabas`, `Query<DB> for ParseQuery`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow. Inline `//~` annotations pin the expected diagnostic locations, so control flow includes both type checking and stderr comparison.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::panic::RefUnwindSafe`.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior. Changing spans, wording-sensitive annotations, or the number/order of expected diagnostics can cause false failures or hide a regression. Cycle/overflow tests are especially sensitive to caching, recursion limits, and ambiguity handling; small simplifications can remove the failure mode.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/solver-cycles/cycle-via-builtin-auto-trait-impl.rs`: compile-fail UI test with 1 expected error annotations. There are no top-level compiletest directives, so default UI-test behavior and inline annotations are the main signal. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
