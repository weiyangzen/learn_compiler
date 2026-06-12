# Research: sources/rust-clippy/tests/ui/collapsible_match2.rs

## Purpose

This Clippy UI fixture exercises `collapsible_match` lint behavior. Active lint configuration in the file targets `clippy::collapsible_match` or closely related lint interactions. The source contains 5 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn lint_cases`, `fn no_lint`, `fn make`, `fn foo`, `fn main`, `macro mac`.
- Crate/item attributes include `#![warn(clippy::collapsible_match)]`, `#![allow( clippy::needless_return, clippy::no_effect, clippy::single_match, clippy::needless_borrow )]`.
- Important exercised APIs include vector collections, string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, match expressions, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 10: `// if guards on outer match`; line 12: `match res_opt {`; line 13: `Ok(val) if make() => match val {`; line 14: `//~^ collapsible_match`; line 20: `match res_opt {`; line 21: `Ok(val) => match val {`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `collapsible_match2.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::collapsible_match`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 5.
- Sample expected markers: line 14: `//~^ collapsible_match`; line 22: `//~^ collapsible_match`; line 37: `//~^ collapsible_match`; line 55: `//~^ collapsible_match`; line 65: `//~^ collapsible_match`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

