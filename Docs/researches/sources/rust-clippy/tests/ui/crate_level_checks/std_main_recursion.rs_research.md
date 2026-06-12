# Research: sources/rust-clippy/tests/ui/crate_level_checks/std_main_recursion.rs

## Purpose

This Clippy UI fixture exercises crate-level Clippy behavior for `std_main_recursion`. Active lint configuration in the file targets `clippy::main_recursion` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`.
- Crate/item attributes include `#[warn(clippy::main_recursion)]`, `#[allow(unconditional_recursion)]`.

## Control Flow

- The exercised control-flow forms include macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 6: `//~^ main_recursion`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crate_level_checks/std_main_recursion.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::main_recursion`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 6: `//~^ main_recursion`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

