# Research: sources/rust-clippy/tests/ui/cfg_attr_cargo_clippy.rs

## Purpose

This Clippy UI fixture exercises `deprecated_clippy_cfg_attr` lint behavior. Active lint configuration in the file targets `clippy::deprecated_clippy_cfg_attr` or closely related lint interactions. The source contains 7 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `struct Bar`.
- Crate/item attributes include `#![warn(clippy::deprecated_clippy_cfg_attr)]`, `#![allow(clippy::non_minimal_cfg)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 4: `//~^ deprecated_clippy_cfg_attr`; line 7: `//~^ deprecated_clippy_cfg_attr`; line 9: `//~^ deprecated_clippy_cfg_attr`; line 11: `//~^ deprecated_clippy_cfg_attr`; line 13: `//~^ deprecated_clippy_cfg_attr`; line 15: `//~^ deprecated_clippy_cfg_attr`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cfg_attr_cargo_clippy.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::deprecated_clippy_cfg_attr`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Configuration-dependent examples can behave differently when compile flags, revisions, or test harness cfgs change.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 7.
- Sample expected markers: line 4: `//~^ deprecated_clippy_cfg_attr`; line 7: `//~^ deprecated_clippy_cfg_attr`; line 9: `//~^ deprecated_clippy_cfg_attr`; line 11: `//~^ deprecated_clippy_cfg_attr`; line 13: `//~^ deprecated_clippy_cfg_attr`; line 15: `//~^ deprecated_clippy_cfg_attr`; plus 1 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

