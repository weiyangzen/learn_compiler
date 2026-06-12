# Research: sources/rust-clippy/tests/ui/boxed_local.rs

## Purpose

This Clippy UI fixture exercises `boxed_local` lint behavior. Active lint configuration in the file targets `clippy::boxed_local` or closely related lint interactions. The source contains 4 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn foo`, `fn bar`, `fn main`, `fn ok_box_trait`, `fn warn_call`, `fn warn_arg`, `fn nowarn_closure_arg`, `fn warn_rename_call`, `fn warn_notuse`, `fn warn_pass`, `fn nowarn_return`, `fn nowarn_move`, `fn nowarn_call`, `fn nowarn_pass`, `fn needs`, `fn take_box`, `fn take_ref`, `fn nowarn_ref_take`, `fn nowarn_match`, `fn warn_match`, plus 29 more.
- Crate/item attributes include `#![allow( clippy::borrowed_box, clippy::needless_pass_by_value, clippy::unused_unit, clippy::redundant_clone, clippy:...`, `#![warn(clippy::boxed_local)]`, `#[allow(missing_abi)]`, `#[expect(clippy::boxed_local)]`.
- Important exercised APIs include boxed values and `Box` constructors, string, byte, or character iterator APIs, Rust `as` casts, `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include match expressions, closures, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`, `bar`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 41: `//~^ boxed_local`; line 96: `let x = Box::new(A); // moved into a match`; line 97: `match x {`; line 104: `match &x {`; line 124: `//~^ boxed_local`; line 190: `//~^ boxed_local`.

## Dependencies

- Local/import dependencies: `use `super::A``.

## Integration Points

- Located in Clippy UI test tree at `boxed_local.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::boxed_local`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 4.
- Sample expected markers: line 41: `//~^ boxed_local`; line 124: `//~^ boxed_local`; line 190: `//~^ boxed_local`; line 199: `//~^ boxed_local`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

