# Research: sources/rust-clippy/tests/ui/cast_enum_constructor.rs

## Purpose

This Clippy UI fixture exercises `cast_enum_constructor` lint behavior. Active lint configuration in the file targets `clippy::cast_enum_constructor` or closely related lint interactions. The source contains 2 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `enum Foo`, `enum Bar`.
- Crate/item attributes include `#![warn(clippy::cast_enum_constructor)]`, `#![allow(clippy::fn_to_numeric_cast, function_casts_as_integer)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 14: `//~^ cast_enum_constructor`; line 17: `//~^ cast_enum_constructor`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cast_enum_constructor.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_enum_constructor`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 2.
- Sample expected markers: line 14: `//~^ cast_enum_constructor`; line 17: `//~^ cast_enum_constructor`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

