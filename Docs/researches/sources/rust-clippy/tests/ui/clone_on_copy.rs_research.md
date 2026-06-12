# Research: sources/rust-clippy/tests/ui/clone_on_copy.rs

## Purpose

This Clippy UI fixture exercises `clone_on_copy` lint behavior. Active lint configuration in the file targets `clippy::clone_on_copy` or closely related lint interactions. The source contains 10 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn clone`, `fn deref`, `fn go1`, `fn issue4348`, `fn is_ascii`, `fn issue5436`, `fn issue9277`, `struct Foo`, `struct Wrap`, `struct A`, `struct B`, `struct C`, `struct D`, `struct E`, `trait macro_rules`, `impl Foo`, `impl core::ops::Deref for Wrap`, `impl std::ops::Deref for $src`, `impl std::ops::Deref for D`, plus 6 more.
- Crate/item attributes include `#![warn(clippy::clone_on_copy)]`, `#![allow( clippy::redundant_clone, clippy::deref_addrof, clippy::no_effect, clippy::unnecessary_operation, clippy::to...`, `#[expect(clippy::vec_init_then_push)]`.
- Important exercised APIs include vector collections, `Clone`/`Copy` behavior, interior mutability types.

## Control Flow

- The exercised control-flow forms include macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue4348`, `issue5436`, `issue9277`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 15: `//~^ clone_on_copy`; line 20: `//~^ clone_on_copy`; line 24: `//~^ clone_on_copy`; line 28: `//~^ clone_on_copy`; line 43: `//~^ clone_on_copy`; line 54: `//~^ clone_on_copy`.

## Dependencies

- Local/import dependencies: `use `std::cell::RefCell``.

## Integration Points

- Located in Clippy UI test tree at `clone_on_copy.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::clone_on_copy`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 10.
- Sample expected markers: line 15: `//~^ clone_on_copy`; line 20: `//~^ clone_on_copy`; line 24: `//~^ clone_on_copy`; line 28: `//~^ clone_on_copy`; line 43: `//~^ clone_on_copy`; line 54: `//~^ clone_on_copy`; plus 4 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

