# Research: sources/rust-clippy/tests/ui/crate_in_macro_def.rs

## Purpose

This Clippy UI fixture exercises `crate_in_macro_def` lint behavior. Active lint configuration in the file targets `clippy::crate_in_macro_def` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `macro print_message_hygienic`, `macro print_message_unhygienic`, `macro print_message_unhygienic_intentionally`, `macro print_message_not_exported`, `const MESSAGE`, `const CALLER_PROVIDED_MESSAGE`, `mod hygienic`, `mod unhygienic`, `mod unhygienic_intentionally`, `mod not_exported`.
- Crate/item attributes include `#![warn(clippy::crate_in_macro_def)]`, `#[allow(clippy::crate_in_macro_def)]`.
- Important exercised APIs include string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include macros, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 19: `//~^ crate_in_macro_def`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crate_in_macro_def.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::crate_in_macro_def`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 19: `//~^ crate_in_macro_def`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

