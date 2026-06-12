# Research: sources/rust-clippy/tests/ui/collapsible_if_unfixable.rs

## Purpose

This Clippy UI fixture exercises `collapsible_if` lint behavior. Active lint configuration in the file targets `clippy::collapsible_if` or closely related lint interactions. The source contains 2 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn issue13365`, `fn issue16715`.
- Crate/item attributes include `#![warn(clippy::collapsible_if)]`, `#[expect(clippy::collapsible_if)]`, `#[allow(unexpected_cfgs)]`.

## Control Flow

- The exercised control-flow forms include if/else branches, macros.
- Named scenario functions include `issue13365`, `issue16715`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@ no-rustfix`; line 7: `if true {`; line 10: `if true {}`; line 12: `//~^^^ ERROR: this lint expectation is unfulfilled`; line 14: `if true {`; line 17: `if true {}`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `collapsible_if_unfixable.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::collapsible_if`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.
- Configuration-dependent examples can behave differently when compile flags, revisions, or test harness cfgs change.

## Test/Build Signals

- Compiletest directives: `//@ no-rustfix`.
- Expected diagnostic marker count: 2.
- Sample expected markers: line 12: `//~^^^ ERROR: this lint expectation is unfulfilled`; line 19: `//~^^^^ ERROR: this lint expectation is unfulfilled`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

