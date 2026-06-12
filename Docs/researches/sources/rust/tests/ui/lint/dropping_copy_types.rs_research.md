# Research: sources/rust/tests/ui/lint/dropping_copy_types.rs

## Purpose
Exercises diagnostics for `drop` calls on `Copy` values and, where applicable, machine-applicable suggestions. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![warn(dropping_copy_types)]
- Lint knobs referenced: lint dropping_copy_types
- Declared Rust items include struct SomeStruct, struct AnotherStruct, impl Clone for AnotherStruct, fn clone, fn main, fn issue9482, fn println_and, fn issue112653, fn foo, fn bar.

## Control Flow
- Compiletest first applies directives such as check-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::mem::drop
- use std::vec::Vec
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected WARN calls to `std::mem::drop`, expected WARN calls to `std::mem::drop`, expected WARN calls to `std::mem::drop`, expected WARN calls to `std::mem::drop`, expected WARN calls to `std::mem::drop`, expected WARN calls to `std::mem::drop`, expected WARN calls to `std::mem::drop`, expected WARN calls to `std::mem::drop`.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
