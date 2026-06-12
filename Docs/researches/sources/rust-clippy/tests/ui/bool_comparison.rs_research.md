# Research: sources/rust-clippy/tests/ui/bool_comparison.rs

## Purpose

This Clippy UI fixture exercises `bool_comparison` lint behavior. Active lint configuration in the file targets `clippy::bool_comparison` or closely related lint interactions. The source contains 23 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn issue3703`, `fn eq`, `fn partial_cmp`, `fn func`, `fn issue3973`, `fn issue9907`, `fn issue15367`, `fn issue15497`, `fn foo`, `fn bar`, `struct Foo`, `impl PartialEq<bool> for Foo`, `impl PartialEq<Foo> for bool`, `impl PartialOrd<bool> for Foo`, `impl PartialOrd<Foo> for bool`, `macro m`.
- Crate/item attributes include `#![allow(non_local_definitions, clippy::needless_ifs)]`, `#![warn(clippy::bool_comparison)]`, `#![allow(clippy::non_canonical_partial_ord_impl)]`, `#[allow(clippy::unnecessary_cast)]`, `#[allow(clippy::nonminimal_bool)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- The exercised control-flow forms include if/else branches, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue3703`, `issue3973`, `issue9907`, `issue15367`, `issue15497`, `foo`, `bar`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 7: `let _ = if x == true { "yes" } else { "no" };`; line 8: `//~^ bool_comparison`; line 9: `let _ = if x == false { "yes" } else { "no" };`; line 10: `//~^ bool_comparison`; line 11: `let _ = if true == x { "yes" } else { "no" };`; line 12: `//~^ bool_comparison`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `bool_comparison.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::bool_comparison`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.
- Configuration-dependent examples can behave differently when compile flags, revisions, or test harness cfgs change.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 23.
- Sample expected markers: line 8: `//~^ bool_comparison`; line 10: `//~^ bool_comparison`; line 12: `//~^ bool_comparison`; line 14: `//~^ bool_comparison`; line 16: `//~^ bool_comparison`; line 18: `//~^ bool_comparison`; plus 17 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

