# Research: sources/rust/tests/ui/enum-discriminant/eval-error.rs

## Purpose
This UI test checks enum discriminant type checking, const evaluation, representation constraints, overflow, and invalid references in discriminant values. The file-specific focus is `eval-error.rs` (eval error). It carries expected diagnostics such as `ERROR the size for values of type `str` cannot be known at compilation time`, `ERROR field must implement `Copy` or be wrapped in `ManuallyDrop<...>``, `ERROR `Foo` has an unknown layout`, plus 2 more.

## Important APIs/Data Structures
- Types/traits/unions: `Foo`, `Bar`, `Foo2`, `Bar2`, `Foo3`, `Bar3`.
- Functions/methods: `main`.
- Attributes/directives in code: `repr`.
- Expected diagnostics: `ERROR the size for values of type `str` cannot be known at compilation time`, `ERROR field must implement `Copy` or be wrapped in `ManuallyDrop<...>``, `ERROR `Foo` has an unknown layout`, `ERROR unions cannot have zero fields`, `ERROR attribute should be applied to a struct or union`.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 5 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates enum layout rules, const evaluation, discriminant type checking, representation attributes, overflow checking, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- const-eval and enum layout changes can alter overflow timing or diagnostic locations.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 5 marker(s) are present.
- The source has 37 line(s), so review should focus on the local regression rather than broad project behavior.
