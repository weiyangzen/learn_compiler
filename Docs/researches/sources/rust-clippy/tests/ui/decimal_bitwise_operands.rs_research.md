# Research: sources/rust-clippy/tests/ui/decimal_bitwise_operands.rs

## Purpose

This Clippy UI fixture exercises `decimal_bitwise_operands` lint behavior. Active lint configuration in the file targets `clippy::decimal_bitwise_operands` or closely related lint interactions. The source contains 25 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `macro bitwise_op`, `const SOME_CONST`.
- Crate/item attributes include `#![allow( clippy::erasing_op, clippy::no_effect, clippy::unnecessary_operation, clippy::unnecessary_cast, clippy::op_...`, `#![warn(clippy::decimal_bitwise_operands)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- The exercised control-flow forms include macros, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 21: `x & 9_8765_4321; //~ decimal_bitwise_operands`; line 22: `x & 100_i32; //~ decimal_bitwise_operands`; line 23: `x | (/* comment */99); //~ decimal_bitwise_operands`; line 24: `x ^ (99); //~ decimal_bitwise_operands`; line 25: `x &= 99; //~ decimal_bitwise_operands`; line 26: `x |= { 99 }; //~ decimal_bitwise_operands`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `decimal_bitwise_operands.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::decimal_bitwise_operands`.
- Follow-up diagnostic markers (`//~|`) tie secondary notes/help output to the same primary diagnostic.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 25.
- Sample expected markers: line 21: `x & 9_8765_4321; //~ decimal_bitwise_operands`; line 22: `x & 100_i32; //~ decimal_bitwise_operands`; line 23: `x | (/* comment */99); //~ decimal_bitwise_operands`; line 24: `x ^ (99); //~ decimal_bitwise_operands`; line 25: `x &= 99; //~ decimal_bitwise_operands`; line 26: `x |= { 99 }; //~ decimal_bitwise_operands`; plus 19 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

