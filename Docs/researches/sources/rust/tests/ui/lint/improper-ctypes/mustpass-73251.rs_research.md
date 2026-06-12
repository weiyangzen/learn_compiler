# Research: sources/rust/tests/ui/lint/improper-ctypes/mustpass-73251.rs

## Purpose
Exercises FFI type-layout validation lints for extern declarations or exported ABI surfaces using the concrete types declared in this file. This source is a FFI safety lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(type_alias_impl_trait)], #![deny(improper_ctypes)]
- Lint knobs referenced: lint improper_ctypes
- Linkage/FFI attributes and extern surfaces: extern ABI C
- Declared Rust items include trait Foo, impl Foo for (), impl Foo<Assoc = u32>;, type Assoc, type Assoc, type Bar, fn assign, fn lint_me, fn main.

## Control Flow
- Compiletest first applies directives such as check-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: check-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
