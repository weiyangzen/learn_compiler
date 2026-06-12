# Research: sources/rust-clippy/tests/ui/cast_size.rs

## Purpose

This Clippy UI fixture exercises `cast_precision_loss` lint behavior. Active lint configuration in the file targets `clippy::cast_precision_loss` or closely related lint interactions. The source contains 20 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn issue15163`, `const eval`, `const M`, `const N`.
- Crate/item attributes include `#![warn( clippy::cast_precision_loss, clippy::cast_possible_truncation, clippy::cast_sign_loss, clippy::cast_possible...`, `#![allow(clippy::no_effect, clippy::unnecessary_operation)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- The exercised control-flow forms include const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue15163`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@revisions: r32bit r64bit`; line 2: `//@[r32bit]ignore-bitwidth: 64`; line 3: `//@[r64bit]ignore-bitwidth: 32`; line 4: `//@no-rustfix: only some diagnostics have suggestions`; line 18: `//~^ cast_possible_truncation`; line 25: `//~^ cast_precision_loss`.

## Dependencies

- Compiletest directives affecting dependencies/build: `//@revisions: r32bit r64bit`.

## Integration Points

- Located in Clippy UI test tree at `cast_size.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_precision_loss`.
- Follow-up diagnostic markers (`//~|`) tie secondary notes/help output to the same primary diagnostic.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- Compiletest directives: `//@revisions: r32bit r64bit`, `//@[r32bit]ignore-bitwidth: 64`, `//@[r64bit]ignore-bitwidth: 32`, `//@no-rustfix: only some diagnostics have suggestions`.
- Expected diagnostic marker count: 20.
- Sample expected markers: line 18: `//~^ cast_possible_truncation`; line 25: `//~^ cast_precision_loss`; line 27: `//~^ cast_precision_loss`; line 29: `//~^ cast_precision_loss`; line 31: `//~^ cast_precision_loss`; line 36: `//~^ cast_possible_truncation`; plus 14 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

