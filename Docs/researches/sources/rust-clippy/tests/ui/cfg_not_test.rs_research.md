# Research: sources/rust-clippy/tests/ui/cfg_not_test.rs

## Purpose

This Clippy UI fixture exercises `cfg_not_test` lint behavior. Active lint configuration in the file targets `clippy::cfg_not_test` or closely related lint interactions. The source contains 5 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn important_check`, `fn main`, `fn foo`, `fn bar`, `fn baz`, `struct CfgNotTest`, `mod tests`.
- Crate/item attributes include `#![allow(unused)]`, `#![warn(clippy::cfg_not_test)]`.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`, `bar`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 9: `//~^ cfg_not_test`; line 14: `//~^ cfg_not_test`; line 27: `//~^ cfg_not_test`; line 30: `//~^ cfg_not_test`; line 33: `//~^ cfg_not_test`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cfg_not_test.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cfg_not_test`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Configuration-dependent examples can behave differently when compile flags, revisions, or test harness cfgs change.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 5.
- Sample expected markers: line 9: `//~^ cfg_not_test`; line 14: `//~^ cfg_not_test`; line 27: `//~^ cfg_not_test`; line 30: `//~^ cfg_not_test`; line 33: `//~^ cfg_not_test`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

