# Research: sources/rust-clippy/tests/ui/dbg_macro/dbg_macro_unfixable.rs

## Purpose

This Clippy UI fixture exercises `dbg_macro` lint behavior for `dbg_macro_unfixable`. Active lint configuration in the file targets `clippy::dbg_macro` or closely related lint interactions. The source contains 5 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `mod submodule`.
- Crate/item attributes include `#![warn(clippy::dbg_macro)]`.

## Control Flow

- The exercised control-flow forms include macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 1: `//@no-rustfix: overlapping suggestions`; line 2: `//@error-in-other-file:`; line 10: `//~^ dbg_macro`; line 11: `//~| dbg_macro`; line 12: `//~| dbg_macro`; line 15: `//~^ dbg_macro`.

## Dependencies

- Local/import dependencies: `sources/rust-clippy/tests/ui/dbg_macro/auxiliary/submodule.rs`.

## Integration Points

- Located in Clippy UI test tree at `dbg_macro/dbg_macro_unfixable.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::dbg_macro`.
- Follow-up diagnostic markers (`//~|`) tie secondary notes/help output to the same primary diagnostic.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix: overlapping suggestions`, `//@error-in-other-file:`.
- Expected diagnostic marker count: 5.
- Sample expected markers: line 10: `//~^ dbg_macro`; line 11: `//~| dbg_macro`; line 12: `//~| dbg_macro`; line 15: `//~^ dbg_macro`; line 16: `//~| dbg_macro`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

