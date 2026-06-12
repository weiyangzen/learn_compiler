# Research: sources/rust-clippy/tests/ui/cast.rs

## Purpose

This Clippy UI fixture exercises `cast_precision_loss` lint behavior. Active lint configuration in the file targets `clippy::cast_precision_loss` or closely related lint interactions. The source contains 95 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn test`, `fn avoid_subtract_overflow`, `fn issue11426`, `fn issue11642`, `fn square`, `fn foo`, `fn issue11738`, `fn issue12506`, `fn issue12721`, `fn x`, `fn msrv_supports_cast_signed`, `fn msrv_doesnt_supports_cast_signed`, `fn issue16045`, `fn f`, `enum E1`, `enum E2`, `enum E3`, `enum E4`, `enum E5`, plus 18 more.
- Crate/item attributes include `#![warn( clippy::cast_precision_loss, clippy::cast_possible_truncation, clippy::cast_sign_loss, clippy::cast_possible...`, `#![allow( clippy::cast_abs_to_unsigned, clippy::no_effect, clippy::unnecessary_min_or_max, clippy::unnecessary_operat...`.
- Important exercised APIs include Rust `as` casts, `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include closures, macros, unsafe blocks, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `test`, `issue11426`, `issue11642`, `foo`, `issue11738`, `issue12506`, `issue12721`, `issue16045`, `f`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@no-rustfix: only some diagnostics have suggestions`; line 24: `//~^ cast_precision_loss`; line 28: `//~^ cast_precision_loss`; line 31: `//~^ cast_precision_loss`; line 35: `//~^ cast_precision_loss`; line 39: `//~^ cast_precision_loss`.

## Dependencies

- Local/import dependencies: `use `signed     (-99999999999i64).min(1) as i8``.

## Integration Points

- Located in Clippy UI test tree at `cast.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_precision_loss`.
- Follow-up diagnostic markers (`//~|`) tie secondary notes/help output to the same primary diagnostic.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix: only some diagnostics have suggestions`.
- Expected diagnostic marker count: 95.
- Sample expected markers: line 24: `//~^ cast_precision_loss`; line 28: `//~^ cast_precision_loss`; line 31: `//~^ cast_precision_loss`; line 35: `//~^ cast_precision_loss`; line 39: `//~^ cast_precision_loss`; line 42: `//~^ cast_precision_loss`; plus 89 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

