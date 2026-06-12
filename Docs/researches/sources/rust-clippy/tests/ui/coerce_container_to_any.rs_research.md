# Research: sources/rust-clippy/tests/ui/coerce_container_to_any.rs

## Purpose

This Clippy UI fixture exercises `coerce_container_to_any` lint behavior. Active lint configuration in the file targets `clippy::coerce_container_to_any` or closely related lint interactions. The source contains 5 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn f`.
- Crate/item attributes include `#![warn(clippy::coerce_container_to_any)]`, `#[allow(clippy::needless_borrow)]`.
- Important exercised APIs include boxed values and `Box` constructors.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `f`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 10: `//~^ coerce_container_to_any`; line 13: `//~^ coerce_container_to_any`; line 16: `//~^ coerce_container_to_any`; line 19: `//~^ coerce_container_to_any`; line 22: `//~^ coerce_container_to_any`.

## Dependencies

- Local/import dependencies: `use `std::any::Any``.

## Integration Points

- Located in Clippy UI test tree at `coerce_container_to_any.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::coerce_container_to_any`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 5.
- Sample expected markers: line 10: `//~^ coerce_container_to_any`; line 13: `//~^ coerce_container_to_any`; line 16: `//~^ coerce_container_to_any`; line 19: `//~^ coerce_container_to_any`; line 22: `//~^ coerce_container_to_any`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

