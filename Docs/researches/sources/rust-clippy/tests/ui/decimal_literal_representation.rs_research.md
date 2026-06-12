# Research: sources/rust-clippy/tests/ui/decimal_literal_representation.rs

## Purpose

This Clippy UI fixture exercises `decimal_literal_representation` lint behavior. Active lint configuration in the file targets `clippy::decimal_literal_representation` or closely related lint interactions. The source contains 7 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`.
- Crate/item attributes include `#[warn(clippy::decimal_literal_representation)]`, `#[allow(unused_variables)]`, `#[allow(overflowing_literals)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 17: `//~^ decimal_literal_representation`; line 19: `//~^ decimal_literal_representation`; line 21: `//~^ decimal_literal_representation`; line 23: `//~^ decimal_literal_representation`; line 26: `//~^ decimal_literal_representation`; line 28: `//~^ decimal_literal_representation`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `decimal_literal_representation.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::decimal_literal_representation`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 7.
- Sample expected markers: line 17: `//~^ decimal_literal_representation`; line 19: `//~^ decimal_literal_representation`; line 21: `//~^ decimal_literal_representation`; line 23: `//~^ decimal_literal_representation`; line 26: `//~^ decimal_literal_representation`; line 28: `//~^ decimal_literal_representation`; plus 1 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

