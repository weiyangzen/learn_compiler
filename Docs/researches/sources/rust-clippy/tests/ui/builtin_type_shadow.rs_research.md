# Research: sources/rust-clippy/tests/ui/builtin_type_shadow.rs

## Purpose

This Clippy UI fixture exercises `builtin_type_shadow` lint behavior. Active lint configuration in the file targets `clippy::builtin_type_shadow` or closely related lint interactions. The source contains 2 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn foo`, `fn main`.
- Crate/item attributes include `#![warn(clippy::builtin_type_shadow)]`, `#![allow(non_camel_case_types)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 5: `//~^ builtin_type_shadow`; line 6: `42 //~ ERROR: mismatched type`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `builtin_type_shadow.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::builtin_type_shadow`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 2.
- Sample expected markers: line 5: `//~^ builtin_type_shadow`; line 6: `42 //~ ERROR: mismatched type`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

