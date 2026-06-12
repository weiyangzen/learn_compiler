# Research: sources/rust-clippy/tests/ui/confusing_method_to_numeric_cast.rs

## Purpose

This Clippy UI fixture exercises `confusing_method_to_numeric_cast` lint behavior. Active lint configuration in the file targets `clippy::confusing_method_to_numeric_cast` or closely related lint interactions. The source contains 8 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`.
- Crate/item attributes include `#![feature(float_minimum_maximum)]`, `#![warn(clippy::confusing_method_to_numeric_cast)]`, `#![allow(function_casts_as_integer)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 6: `let _ = u16::max as usize; //~ confusing_method_to_numeric_cast`; line 7: `let _ = u16::min as usize; //~ confusing_method_to_numeric_cast`; line 8: `let _ = u16::max_value as usize; //~ confusing_method_to_numeric_cast`; line 9: `let _ = u16::min_value as usize; //~ confusing_method_to_numeric_cast`; line 11: `let _ = f32::maximum as usize; //~ confusing_method_to_numeric_cast`; line 12: `let _ = f32::max as usize; //~ confusing_method_to_numeric_cast`.

## Dependencies

- Nightly feature gates used: `float_minimum_maximum`.

## Integration Points

- Located in Clippy UI test tree at `confusing_method_to_numeric_cast.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::confusing_method_to_numeric_cast`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 8.
- Sample expected markers: line 6: `let _ = u16::max as usize; //~ confusing_method_to_numeric_cast`; line 7: `let _ = u16::min as usize; //~ confusing_method_to_numeric_cast`; line 8: `let _ = u16::max_value as usize; //~ confusing_method_to_numeric_cast`; line 9: `let _ = u16::min_value as usize; //~ confusing_method_to_numeric_cast`; line 11: `let _ = f32::maximum as usize; //~ confusing_method_to_numeric_cast`; line 12: `let _ = f32::max as usize; //~ confusing_method_to_numeric_cast`; plus 2 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

