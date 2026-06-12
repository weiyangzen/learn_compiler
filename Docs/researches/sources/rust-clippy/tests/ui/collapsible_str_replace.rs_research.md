# Research: sources/rust-clippy/tests/ui/collapsible_str_replace.rs

## Purpose

This Clippy UI fixture exercises `collapsible_str_replace` lint behavior. Active lint configuration in the file targets `clippy::collapsible_str_replace` or closely related lint interactions. The source contains 14 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn get_filter`, `fn main`, `fn msrv_1_57`, `fn msrv_1_58`.
- Crate/item attributes include `#![allow(unused)]`, `#![warn(clippy::collapsible_str_replace)]`.

## Control Flow

- The exercised control-flow forms include closures, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 19: `//~^ collapsible_str_replace`; line 22: `//~^ collapsible_str_replace`; line 25: `//~^ collapsible_str_replace`; line 29: `//~^ collapsible_str_replace`; line 35: `//~^ collapsible_str_replace`; line 38: `//~^ collapsible_str_replace`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `collapsible_str_replace.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::collapsible_str_replace`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 14.
- Sample expected markers: line 19: `//~^ collapsible_str_replace`; line 22: `//~^ collapsible_str_replace`; line 25: `//~^ collapsible_str_replace`; line 29: `//~^ collapsible_str_replace`; line 35: `//~^ collapsible_str_replace`; line 38: `//~^ collapsible_str_replace`; plus 8 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

