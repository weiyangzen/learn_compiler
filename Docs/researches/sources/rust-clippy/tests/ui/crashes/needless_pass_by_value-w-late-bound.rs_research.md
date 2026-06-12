# Research: sources/rust-clippy/tests/ui/crashes/needless_pass_by_value-w-late-bound.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `needless_pass_by_value_w_late_bound`. Active lint configuration in the file targets `clippy::needless_pass_by_value` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn test`, `fn main`, `struct Foo`.
- Crate/item attributes include `#![warn(clippy::needless_pass_by_value)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `test`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 8: `//~^ needless_pass_by_value`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crashes/needless_pass_by_value-w-late-bound.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 8: `//~^ needless_pass_by_value`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

