# Research: sources/rust/tests/ui/traits/principal-less-objects.rs

## Purpose

`sources/rust/tests/ui/traits/principal-less-objects.rs` is a Rust compiler UI test covering trait object semantics. It is structured as a pass-oriented UI test for the trait system/type checker rather than as reusable library code. The source comments call out: Check that trait objects without a principal codegen properly.; Array is to make sure the size is not exactly pointer-size, so.

## Important APIs and Data Structures

Traits: `objects`, `TypeEq`. Structs: `SetOnDrop`. Type aliases: `are`. Functions: `drop`, `assert_types_eq`, `main`. Impl targets: `Drop for SetOnDrop<'a>`, `TypeEq<T> for T`. Imports reference `std::sync::atomic::{AtomicUsize, Ordering}`, `std::mem`.

## Control Flow

Compilation reaches `main`, where the test constructs values, invokes methods/functions, or forces coercions so rustc must evaluate the targeted obligations. Helper functions such as `drop`, `assert_types_eq` provide the concrete obligation sites. The impl blocks create candidate selection paths and associated obligations for `Drop for SetOnDrop<'a>`, `TypeEq<T> for T`. Trait definitions and bounds establish the solver goals that are expected to pass, fail, remain ambiguous, or avoid overflow.

## Dependencies

Dependencies are limited to the Rust standard/core/prelude APIs visible in the file and the compiler UI-test harness directives embedded in comments. Explicit imports include `std::sync::atomic::{AtomicUsize, Ordering}`, `std::mem`.

## Integration Points

The file integrates with Rust compiletest as a `tests/ui` fixture; the path and inline comments determine how rustc is invoked and how diagnostics are checked.

## Risks

Because this is a compiler regression test, the primary risk is weakening the obligation trigger or moving diagnostics so the test no longer protects the intended solver behavior.

## Test and Build Signals

The local signal is the compiletest outcome for `sources/rust/tests/ui/traits/principal-less-objects.rs`: pass-oriented UI test with no inline diagnostic-count annotations. Relevant directives: `run-pass`. A targeted validation would run the Rust UI test harness for this path and compare any generated stderr against the checked-in expectations.
