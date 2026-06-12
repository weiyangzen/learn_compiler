# Research: sources/rust-clippy/tests/ui/crate_level_checks/no_std_swap.rs

## Purpose

This Clippy UI fixture exercises crate-level Clippy behavior for `no_std_swap`. Active lint configuration in the file targets `clippy::no_std_swap` or closely related lint interactions. Compiletest mode signals present in the file include no_std. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`.
- Crate/item attributes include `#![no_std]`, `#![crate_type = "lib"]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 11: `//~^ almost_swapped`.

## Dependencies

- Local/import dependencies: `use `core::panic::PanicInfo``.
- The crate is compiled under `#![no_std]`, so it intentionally avoids normal `std` prelude assumptions.

## Integration Points

- Located in Clippy UI test tree at `crate_level_checks/no_std_swap.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::no_std_swap`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- `no_std`/`no_core` setup is sensitive to lang item, prelude, and target assumptions.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 11: `//~^ almost_swapped`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

