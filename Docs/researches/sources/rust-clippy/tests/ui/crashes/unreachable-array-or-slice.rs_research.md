# Research: sources/rust-clippy/tests/ui/crashes/unreachable-array-or-slice.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `unreachable_array_or_slice`. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `struct Foo`.

## Control Flow

- The exercised control-flow forms include match expressions.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 5: `//~^ ERROR: cannot find `Self` in this scope`; line 6: `match [5, 5, 5, 5] {`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crashes/unreachable-array-or-slice.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 5: `//~^ ERROR: cannot find `Self` in this scope`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

