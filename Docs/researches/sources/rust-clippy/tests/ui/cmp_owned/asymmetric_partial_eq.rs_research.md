# Research: sources/rust-clippy/tests/ui/cmp_owned/asymmetric_partial_eq.rs

## Purpose

This Clippy UI fixture exercises `cmp_owned` lint behavior in the `asymmetric_partial_eq` comparison scenario. Active lint configuration in the file targets `clippy::asymmetric_partial_eq` or closely related lint interactions. The source contains 6 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn to_owned`, `fn borrow`, `fn eq`, `fn compare`, `fn fmt`, `fn main`, `struct Owned`, `struct Borrowed`, `trait impls`, `impl ToOwned for Borrowed`, `impl std::borrow::Borrow<Borrowed> for Owned`, `impl PartialEq<Owned> for Borrowed`, `impl PartialEq<Borrowed> for Owned`, `impl PartialEq<T> for Borrowed where T: AsRef<str> + ?Sized,`, `impl std::fmt::Display for Borrowed`, `macro impl_types`, `static VALUE`, `mod borrowed_eq_owned`, `mod owned_eq_borrowed`, `mod issue_4874`, plus 1 more.
- Crate/item attributes include `#![allow( unused, clippy::needless_ifs, clippy::redundant_clone, clippy::derive_partial_eq_without_eq )]`.

## Control Flow

- The exercised control-flow forms include if/else branches, macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 46: `if borrowed.to_owned() == owned {}`; line 47: `//~^ cmp_owned`; line 48: `if owned == borrowed.to_owned() {}`; line 49: `//~^ cmp_owned`; line 67: `if owned == borrowed.to_owned() {}`; line 68: `//~^ cmp_owned`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cmp_owned/asymmetric_partial_eq.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::asymmetric_partial_eq`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 6.
- Sample expected markers: line 47: `//~^ cmp_owned`; line 49: `//~^ cmp_owned`; line 68: `//~^ cmp_owned`; line 70: `//~^ cmp_owned`; line 97: `//~^ cmp_owned`; line 99: `//~^ cmp_owned`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

