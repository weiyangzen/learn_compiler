# Research: sources/rust-clippy/tests/ui/collapsible_match.rs

## Purpose

This Clippy UI fixture exercises `collapsible_match` lint behavior. Active lint configuration in the file targets `clippy::collapsible_match` or closely related lint interactions. The source contains 17 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn lint_cases`, `fn negative_cases`, `fn test_1`, `fn test_2`, `fn struct_field_pat_with_binding_mode`, `fn issue_14155`, `fn lint_emitted_at_right_node`, `fn make`, `fn foo`, `fn take`, `fn main`, `fn issue16875`, `fn issue16705`, `fn takes_ownership`, `fn borrows_mut`, `struct Error`, `enum E`, `enum Issue9647`, `enum Token`, `macro mac`, plus 3 more.
- Crate/item attributes include `#![warn(clippy::collapsible_match)]`, `#![allow( clippy::collapsible_if, clippy::equatable_if_let, clippy::needless_return, clippy::no_effect, clippy::singl...`, `#[expect(clippy::collapsible_match)]`.
- Important exercised APIs include string, byte, or character iterator APIs, Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, match expressions, loops, closures, macros, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `test_1`, `test_2`, `issue_14155`, `foo`, `issue16875`, `issue16705`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 13: `// match without block`; line 14: `match res_opt {`; line 15: `Ok(val) => match val {`; line 16: `//~^ collapsible_match`; line 23: `// match with block`; line 24: `match res_opt {`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `collapsible_match.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::collapsible_match`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 17.
- Sample expected markers: line 16: `//~^ collapsible_match`; line 26: `//~^ collapsible_match`; line 36: `//~^ collapsible_match`; line 45: `//~^ collapsible_match`; line 58: `//~^ collapsible_match`; line 68: `//~^ collapsible_match`; plus 11 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

