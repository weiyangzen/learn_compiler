# Research: sources/rust-clippy/tests/ui/cognitive_complexity_attr_used.rs

## Purpose

This Clippy UI fixture exercises `cognitive_complexity` lint behavior. Active lint configuration in the file targets `clippy::cognitive_complexity` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn kaboom`.
- Crate/item attributes include `#![warn(unused, clippy::cognitive_complexity)]`, `#![allow(unused_crate_dependencies)]`.

## Control Flow

- The exercised control-flow forms include if/else branches, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 10: `//~^ cognitive_complexity`; line 12: `if 42 == 43 {`; line 14: `} else if "cake" == "lie" {`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cognitive_complexity_attr_used.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cognitive_complexity`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 10: `//~^ cognitive_complexity`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

