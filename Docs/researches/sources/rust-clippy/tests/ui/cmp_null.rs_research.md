# Research: sources/rust-clippy/tests/ui/cmp_null.rs

## Purpose

This Clippy UI fixture exercises `cmp_null` lint behavior. Active lint configuration in the file targets `clippy::cmp_null` or closely related lint interactions. The source contains 7 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn issue15010`, `fn issue16281`, `struct Container`, `macro dot_value`, `const usize`, `const i32`.
- Crate/item attributes include `#![warn(clippy::cmp_null)]`, `#![allow(clippy::manual_assert_eq)]`.
- Important exercised APIs include Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, macros, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue15010`, `issue16281`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 9: `if p == ptr::null() {`; line 10: `//~^ cmp_null`; line 14: `if ptr::null() == p {`; line 15: `//~^ cmp_null`; line 22: `if m == ptr::null_mut() {`; line 23: `//~^ cmp_null`.

## Dependencies

- Local/import dependencies: `use `std::ptr``.

## Integration Points

- Located in Clippy UI test tree at `cmp_null.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cmp_null`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 7.
- Sample expected markers: line 10: `//~^ cmp_null`; line 15: `//~^ cmp_null`; line 23: `//~^ cmp_null`; line 28: `//~^ cmp_null`; line 34: `//~^ cmp_null`; line 40: `//~^ cmp_null`; plus 1 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

