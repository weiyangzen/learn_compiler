# Research: sources/rust-clippy/tests/ui/crashes/missing_const_for_fn_14774.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `missing_const_for_fn_14774`. Active lint configuration in the file targets `clippy::missing_const_for_fn` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn foo`, `fn main`, `struct X`, `static BLOCK_FN_DEF`.
- Crate/item attributes include `#![warn(clippy::missing_const_for_fn)]`.

## Control Flow

- The exercised control-flow forms include const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@compile-flags: -Z validate-mir`; line 5: `//~v missing_const_for_fn`.

## Dependencies

- Compiletest directives affecting dependencies/build: `//@compile-flags: -Z validate-mir`.

## Integration Points

- Located in Clippy UI test tree at `crashes/missing_const_for_fn_14774.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.

## Test/Build Signals

- Compiletest directives: `//@compile-flags: -Z validate-mir`.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 5: `//~v missing_const_for_fn`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

