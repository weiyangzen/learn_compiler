# Research: sources/rust-clippy/tests/ui/collapsible_match_fixable.rs

## Purpose

This Clippy UI fixture exercises `collapsible_match` lint behavior. Active lint configuration in the file targets `clippy::collapsible_match` or closely related lint interactions. The source contains 4 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn issue16558`, `fn issue16875`.
- Crate/item attributes include `#![warn(clippy::collapsible_match)]`, `#![allow(clippy::single_match, clippy::redundant_guards)]`.
- Important exercised APIs include string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, match expressions, macros.
- Named scenario functions include `issue16558`, `issue16875`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 6: `let _ = match opt {`; line 8: `if s == 1 { s } else { 1 }`; line 9: `//~^ collapsible_match`; line 14: `match opt {`; line 16: `(if s == 1 {`; line 17: `//~^ collapsible_match`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `collapsible_match_fixable.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::collapsible_match`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 4.
- Sample expected markers: line 9: `//~^ collapsible_match`; line 17: `//~^ collapsible_match`; line 27: `//~^ collapsible_match`; line 40: `//~^ collapsible_match`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

