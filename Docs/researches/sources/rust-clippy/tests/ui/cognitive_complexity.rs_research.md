# Research: sources/rust-clippy/tests/ui/cognitive_complexity.rs

## Purpose

This Clippy UI fixture exercises `cognitive_complexity` lint behavior. Active lint configuration in the file targets `clippy::cognitive_complexity` or closely related lint interactions. The source contains 24 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn kaboom`, `fn bloo`, `fn lots_of_short_circuits`, `fn lots_of_short_circuits2`, `fn baa`, `fn bar`, `fn dont_warn_on_tests`, `fn barr`, `fn barr2`, `fn barrr`, `fn barrr2`, `fn barrrr`, `fn barrrr2`, `fn cake`, `fn read_file`, `fn void`, `fn mcarton_sees_all`, `fn try_`, `fn try_again`, plus 19 more.
- Crate/item attributes include `#![warn(clippy::cognitive_complexity)]`, `#![allow( clippy::eq_op, clippy::needless_borrows_for_generic_args, clippy::needless_return, clippy::nonminimal_bool,...`.
- Important exercised APIs include vector collections, string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, match expressions, loops, closures, macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `bar`, `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 12: `//~^ cognitive_complexity`; line 14: `if true {`; line 17: `if true {`; line 20: `if true {`; line 23: `if true {`; line 26: `if true {`.

## Dependencies

- Local/import dependencies: `use `std::fs::File``, `use `std::io::{Read, Write}``, `use `std::path::Path``.

## Integration Points

- Located in Clippy UI test tree at `cognitive_complexity.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cognitive_complexity`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 24.
- Sample expected markers: line 12: `//~^ cognitive_complexity`; line 99: `//~^ cognitive_complexity`; line 159: `//~^ cognitive_complexity`; line 162: `//~^ cognitive_complexity`; line 180: `//~^ cognitive_complexity`; line 193: `//~^ cognitive_complexity`; plus 18 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

