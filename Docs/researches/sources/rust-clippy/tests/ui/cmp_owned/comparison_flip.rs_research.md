# Research: sources/rust-clippy/tests/ui/cmp_owned/comparison_flip.rs

## Purpose

This Clippy UI fixture exercises `cmp_owned` lint behavior in the `comparison_flip` comparison scenario. Active lint configuration in the file targets `clippy::comparison_flip` or closely related lint interactions. The source contains 2 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn fmt`, `fn eq`, `struct Foo`, `impl Display for Foo`, `impl PartialEq<&str> for Foo`.
- Important exercised APIs include string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 6: `if a.to_string() != "bar" {`; line 7: `//~^ cmp_owned`; line 11: `if "bar" != a.to_string() {`; line 12: `//~^ cmp_owned`.

## Dependencies

- Local/import dependencies: `use `std::fmt::{self, Display}``.

## Integration Points

- Located in Clippy UI test tree at `cmp_owned/comparison_flip.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::comparison_flip`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 2.
- Sample expected markers: line 7: `//~^ cmp_owned`; line 12: `//~^ cmp_owned`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

