# Research: sources/rust/tests/ui/enum-discriminant/discriminant-ill-typed.rs

## Purpose
This UI test checks enum discriminant type checking, const evaluation, representation constraints, overflow, and invalid references in discriminant values. The file-specific focus is `discriminant-ill-typed.rs` (discriminant ill typed). It carries expected diagnostics such as `ERROR: mismatched types`, `NOTE: expected `i8`, found `u8``, `NOTE: enum variant discriminant`, plus 7 more.

## Important APIs/Data Structures
- Types/traits/unions: `A`.
- Functions/methods: `f_i8`, `f_u8`, `f_i16`, `f_u16`, `f_i32`, `f_u32`, `f_i64`, `f_u64`, `main`.
- Attributes/directives in code: `repr`.
- Expected diagnostics: `ERROR: mismatched types`, `NOTE: expected `i8`, found `u8``, `NOTE: enum variant discriminant`, `NOTE: expected `u8`, found `i8``, `NOTE: expected `i16`, found `u16``, `NOTE: expected `u16`, found `i16``, `NOTE: expected `i32`, found `u32``, `NOTE: expected `u32`, found `i32``, plus 2 more.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 10 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- no explicit external dependency is visible beyond the Rust compiler UI-test harness and language items in this file.

## Integration Points
- Integrates enum layout rules, const evaluation, discriminant type checking, representation attributes, overflow checking, and diagnostics.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- const-eval and enum layout changes can alter overflow timing or diagnostic locations.

## Test/Build Signals
- Expected diagnostics are part of the pass condition: 10 marker(s) are present.
- The source has 122 line(s), so review should focus on the local regression rather than broad project behavior.
