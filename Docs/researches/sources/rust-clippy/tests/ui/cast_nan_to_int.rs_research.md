# Research: sources/rust-clippy/tests/ui/cast_nan_to_int.rs

## Purpose

This Clippy UI fixture exercises `cast_nan_to_int` lint behavior. Active lint configuration in the file targets `clippy::cast_nan_to_int` or closely related lint interactions. The source contains 6 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`.
- Crate/item attributes include `#![warn(clippy::cast_nan_to_int)]`, `#![allow(clippy::eq_op)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 8: `//~^ cast_nan_to_int`; line 11: `//~^ cast_nan_to_int`; line 14: `//~^ cast_nan_to_int`; line 17: `//~^ cast_nan_to_int`; line 20: `//~^ cast_nan_to_int`; line 23: `//~^ cast_nan_to_int`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cast_nan_to_int.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_nan_to_int`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 6.
- Sample expected markers: line 8: `//~^ cast_nan_to_int`; line 11: `//~^ cast_nan_to_int`; line 14: `//~^ cast_nan_to_int`; line 17: `//~^ cast_nan_to_int`; line 20: `//~^ cast_nan_to_int`; line 23: `//~^ cast_nan_to_int`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

