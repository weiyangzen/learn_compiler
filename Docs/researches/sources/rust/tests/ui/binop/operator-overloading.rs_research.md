# Research: sources/rust/tests/ui/binop/operator-overloading.rs

## Purpose

`sources/rust/tests/ui/binop/operator-overloading.rs` is a run-pass regression for binary/unary operator typing, overloading, evaluation order, and diagnostics, centered on operator overloading. It records a focused Rust compiler regression case rather than a production module, so its purpose is to preserve the exact acceptance, rejection, or runtime behavior visible to the UI test harness.

## Important APIs/data structures

- functions: `add`, `sub`, `neg`, `not`, `index`, `eq`, `ne`, `main`, `result`.
- structs: `Point`.
- impls: `ops::Add for Point`, `ops::Sub for Point`, `ops::Neg for Point`, `ops::Not for Point`, `ops::Index<bool> for Point`, `cmp::PartialEq for Point`.
- type aliases: `Output`.
- attributes/features: `allow(unused_variables)`, `derive(Copy, Clone, Debug)`.

## Control flow

The test is organized around entry through `main`. Representative calls or macros include `allow`, `derive`, `add`, `sub`, `neg`, `not`, `index`, `eq`, `ne`, `main`, and 2 more. Successful execution and assertions confirm the intended accepted behavior.

## Dependencies

imports `std::cmp`, `std::ops`; standard library APIs.

## Integration points

- compiletest consumes the leading `//@` directives to choose pass/fail mode, flags, target filters, or auxiliary crates.
- language-reference anchors: `expr.arith-logic.behavior`, `expr.array.index.trait`, `expr.negate.results`.

## Risks

runtime assertions must continue to exercise the intended compiler behavior instead of being optimized away operator trait resolution or coercion changes can affect the expected type errors

## Test/build signals

compiletest directives: `run-pass`; runtime assertions are present.
