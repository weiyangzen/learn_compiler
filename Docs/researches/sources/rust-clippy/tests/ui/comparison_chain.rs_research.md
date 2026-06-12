# Research: sources/rust-clippy/tests/ui/comparison_chain.rs

## Purpose

This Clippy UI fixture exercises `comparison_chain` lint behavior. Active lint configuration in the file targets `clippy::comparison_chain` or closely related lint interactions. The source contains 6 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn a`, `fn b`, `fn c`, `fn f`, `fn g`, `fn h`, `fn foo`, `fn same_operation_equals`, `fn same_operation_not_equals`, `fn sign_i8`, `fn needs_parens`, `fn main`, `enum Sign`, `impl Sign`, `const fn`, `static str`, `mod issue_5212`.
- Crate/item attributes include `#![allow(dead_code)]`, `#![warn(clippy::comparison_chain)]`, `#[allow(clippy::float_cmp)]`.

## Control Flow

- The exercised control-flow forms include if/else branches, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `f`, `g`, `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@no-rustfix: has placeholders`; line 11: `if x > y {`; line 16: `if x < y {`; line 18: `} else if x > y {`; line 23: `if x > y {`; line 29: `if x > y {`.

## Dependencies

- Local/import dependencies: `use `super::{a, b, c}``.

## Integration Points

- Located in Clippy UI test tree at `comparison_chain.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::comparison_chain`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix: has placeholders`.
- Expected diagnostic marker count: 6.
- Sample expected markers: line 30: `//~^ comparison_chain`; line 40: `//~^ comparison_chain`; line 50: `//~^ comparison_chain`; line 133: `//~^ comparison_chain`; line 143: `//~^ comparison_chain`; line 250: `//~^ comparison_chain`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

