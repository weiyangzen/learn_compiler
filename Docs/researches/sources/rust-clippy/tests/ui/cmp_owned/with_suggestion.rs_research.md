# Research: sources/rust-clippy/tests/ui/cmp_owned/with_suggestion.rs

## Purpose

This Clippy UI fixture exercises `cmp_owned` lint behavior in the `with_suggestion` comparison scenario. Active lint configuration in the file targets `clippy::cmp_owned` or closely related lint interactions. The source contains 11 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn with_to_string`, `fn eq`, `fn to_owned`, `fn borrow`, `fn issue_8103`, `fn issue16322`, `fn issue16458`, `fn issue16564`, `struct Foo`, `struct Bar`, `struct Baz`, `impl PartialEq for Foo`, `impl ToOwned for Foo`, `impl PartialEq<Foo> for Bar`, `impl std::borrow::Borrow<Foo> for Bar`, `impl ToOwned for Baz`, `macro issue16322_macro_generator`, `macro _make`, `macro t`, plus 6 more.
- Crate/item attributes include `#[warn(clippy::cmp_owned)]`, `#[allow(clippy::unnecessary_operation, clippy::no_effect, unused_must_use, clippy::eq_op)]`, `#[allow(clippy::cmp_owned)]`.
- Important exercised APIs include string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, closures, macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue_8103`, `issue16322`, `issue16458`, `issue16564`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 6: `//~^ cmp_owned`; line 9: `//~^ cmp_owned`; line 17: `//~^ cmp_owned`; line 20: `//~^ cmp_owned`; line 25: `//~^ cmp_owned`; line 28: `//~^ cmp_owned`.

## Dependencies

- Local/import dependencies: `use `_make``.

## Integration Points

- Located in Clippy UI test tree at `cmp_owned/with_suggestion.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cmp_owned`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 11.
- Sample expected markers: line 6: `//~^ cmp_owned`; line 9: `//~^ cmp_owned`; line 17: `//~^ cmp_owned`; line 20: `//~^ cmp_owned`; line 25: `//~^ cmp_owned`; line 28: `//~^ cmp_owned`; plus 5 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

