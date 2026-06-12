# Research: sources/rust-clippy/tests/ui/collapsible_if.rs

## Purpose

This Clippy UI fixture exercises `collapsible_if` lint behavior. Active lint configuration in the file targets `clippy::collapsible_if` or closely related lint interactions. The source contains 12 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn truth`, `fn layout_check`, `fn issue13365`, `fn issue14722`, `fn issue14799`, `fn in_parens`, `fn in_brackets`.
- Crate/item attributes include `#![allow( clippy::assertions_on_constants, clippy::equatable_if_let, clippy::needless_ifs, clippy::nonminimal_bool, c...`, `#[warn(clippy::collapsible_if)]`, `#[expect(clippy::collapsible_if)]`, `#[expect(clippy::style)]`, `#[expect(clippy::all)]`.

## Control Flow

- The exercised control-flow forms include if/else branches, closures, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue13365`, `issue14722`, `issue14799`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 15: `if x == "hello" {`; line 16: `if y == "world" {`; line 20: `//~^^^^^ collapsible_if`; line 22: `if x == "hello" || x == "world" {`; line 23: `if y == "world" || y == "hello" {`; line 27: `//~^^^^^ collapsible_if`.

## Dependencies

- Local/import dependencies: `use `of this comment         if true {             println!("Hello world!")``.

## Integration Points

- Located in Clippy UI test tree at `collapsible_if.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::collapsible_if`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.
- Configuration-dependent examples can behave differently when compile flags, revisions, or test harness cfgs change.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 12.
- Sample expected markers: line 20: `//~^^^^^ collapsible_if`; line 27: `//~^^^^^ collapsible_if`; line 34: `//~^^^^^ collapsible_if`; line 41: `//~^^^^^ collapsible_if`; line 48: `//~^^^^^ collapsible_if`; line 55: `//~^^^^^ collapsible_if`; plus 6 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

