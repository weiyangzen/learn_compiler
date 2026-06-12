# Research: sources/rust-clippy/tests/ui/copy_iterator.rs

## Purpose

This Clippy UI fixture exercises `copy_iterator` lint behavior. Active lint configuration in the file targets `clippy::copy_iterator` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn next`, `fn main`, `struct Countdown`, `impl Iterator for Countdown`, `type Item`.
- Crate/item attributes include `#![warn(clippy::copy_iterator)]`, `#![allow(clippy::manual_inspect)]`.
- Important exercised APIs include `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include closures, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 8: `//~^ copy_iterator`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `copy_iterator.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::copy_iterator`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 8: `//~^ copy_iterator`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

