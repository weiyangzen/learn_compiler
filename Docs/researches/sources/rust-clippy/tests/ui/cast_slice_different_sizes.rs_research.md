# Research: sources/rust-clippy/tests/ui/cast_slice_different_sizes.rs

## Purpose

This Clippy UI fixture exercises `cast_slice_different_sizes` lint behavior. Active lint configuration in the file targets `clippy::cast_slice_different_sizes` or closely related lint interactions. The source contains 14 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn foo`, `fn foo2`, `fn bar`, `fn uwu`, `fn bar2`, `fn bar3`, `fn bar4`, `fn blocks`, `fn more_blocks`, `type loses`, `type conversion`.
- Crate/item attributes include `#![allow(clippy::let_unit_value, clippy::unnecessary_cast)]`.
- Important exercised APIs include Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`, `bar`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@no-rustfix: overlapping suggestions`; line 11: `//~^ cast_slice_different_sizes`; line 14: `//~^ cast_slice_different_sizes`; line 18: `//~^ cast_slice_different_sizes`; line 26: `//~^ cast_slice_different_sizes`; line 29: `//~^ cast_slice_different_sizes`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cast_slice_different_sizes.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_slice_different_sizes`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix: overlapping suggestions`.
- Expected diagnostic marker count: 14.
- Sample expected markers: line 11: `//~^ cast_slice_different_sizes`; line 14: `//~^ cast_slice_different_sizes`; line 18: `//~^ cast_slice_different_sizes`; line 26: `//~^ cast_slice_different_sizes`; line 29: `//~^ cast_slice_different_sizes`; line 48: `//~^ cast_slice_different_sizes`; plus 8 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

