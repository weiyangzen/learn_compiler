# Research: sources/rust-clippy/tests/ui/crate_level_checks/entrypoint_recursion.rs

## Purpose

This Clippy UI fixture exercises crate-level Clippy behavior for `entrypoint_recursion`. Active lint configuration in the file targets `clippy::main_recursion` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn a`, `fn main`.
- Crate/item attributes include `#![feature(rustc_attrs)]`, `#[warn(clippy::main_recursion)]`, `#[allow(unconditional_recursion)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 1: `//@ignore-target: apple`; line 8: `//~^ main_recursion`.

## Dependencies

- Nightly feature gates used: `rustc_attrs`.

## Integration Points

- Located in Clippy UI test tree at `crate_level_checks/entrypoint_recursion.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::main_recursion`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- Compiletest directives: `//@ignore-target: apple`.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 8: `//~^ main_recursion`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

