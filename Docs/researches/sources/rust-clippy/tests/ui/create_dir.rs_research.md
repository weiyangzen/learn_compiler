# Research: sources/rust-clippy/tests/ui/create_dir.rs

## Purpose

This Clippy UI fixture exercises `create_dir` lint behavior. Active lint configuration in the file targets `clippy::create_dir` or closely related lint interactions. The source contains 5 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn create_dir`, `fn main`, `fn with_no_prefix`, `fn with_fs_prefix`, `fn with_full_prefix`, `mod issue14994`.
- Crate/item attributes include `#![allow(unused_must_use)]`, `#![warn(clippy::create_dir)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 11: `//~^ create_dir`; line 13: `//~^ create_dir`; line 24: `//~^ create_dir`; line 30: `//~^ create_dir`; line 35: `//~^ create_dir`.

## Dependencies

- Local/import dependencies: `use `std::fs::create_dir_all``, `use `std::fs::create_dir``, `use `std::fs``.

## Integration Points

- Located in Clippy UI test tree at `create_dir.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::create_dir`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 5.
- Sample expected markers: line 11: `//~^ create_dir`; line 13: `//~^ create_dir`; line 24: `//~^ create_dir`; line 30: `//~^ create_dir`; line 35: `//~^ create_dir`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

