# Research: sources/rust-clippy/tests/ui/checked_conversions.rs

## Purpose

This Clippy UI fixture exercises `checked_conversions` lint behavior. Active lint configuration in the file targets `clippy::checked_conversions` or closely related lint interactions. The source contains 18 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn i64_to_u32`, `fn i64_to_u16`, `fn isize_to_u8`, `fn i64_to_i32`, `fn i64_to_i16`, `fn u32_to_i32`, `fn usize_to_isize`, `fn u32_to_u16`, `fn no_i64_to_i32`, `fn no_isize_to_u8`, `fn i8_to_u8`, `fn issue_8898`, `fn msrv_1_33`, `fn msrv_1_34`, `fn issue16293`, `fn main`, `struct Outer`, `macro dot_inner`, `const fn`.
- Crate/item attributes include `#![allow( clippy::cast_lossless, clippy::legacy_numeric_constants, clippy::no_effect, unused, // Int::max_value will ...`, `#![warn(clippy::checked_conversions)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- The exercised control-flow forms include macros, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue_8898`, `issue16293`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 17: `//~^ checked_conversions`; line 19: `//~^ checked_conversions`; line 24: `//~^ checked_conversions`; line 26: `//~^ checked_conversions`; line 31: `//~^ checked_conversions`; line 33: `//~^ checked_conversions`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `checked_conversions.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::checked_conversions`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 18.
- Sample expected markers: line 17: `//~^ checked_conversions`; line 19: `//~^ checked_conversions`; line 24: `//~^ checked_conversions`; line 26: `//~^ checked_conversions`; line 31: `//~^ checked_conversions`; line 33: `//~^ checked_conversions`; plus 12 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

