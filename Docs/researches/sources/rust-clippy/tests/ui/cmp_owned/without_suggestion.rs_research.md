# Research: sources/rust-clippy/tests/ui/cmp_owned/without_suggestion.rs

## Purpose

This Clippy UI fixture exercises `cmp_owned` lint behavior in the `without_suggestion` comparison scenario. Active lint configuration in the file targets `clippy::without_suggestion` or closely related lint interactions. The source contains 3 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn eq`, `fn to_owned`, `fn borrow`, `fn from`, `struct Foo`, `struct Baz`, `struct Bar`, `struct U32Wrapper`, `impl PartialEq for Foo`, `impl ToOwned for Foo`, `impl ToOwned for Baz`, `impl PartialEq<Foo> for Bar`, `impl std::borrow::Borrow<Foo> for Bar`, `impl From<u32> for U32Wrapper`, `impl PartialEq<u32> for U32Wrapper`, `impl PartialEq<U32Wrapper> for u32`, `static FOO`, `type Owned`.
- Crate/item attributes include `#![allow(clippy::unnecessary_operation)]`, `#![allow(clippy::implicit_clone)]`.
- Important exercised APIs include `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 8: `//~^ cmp_owned`; line 13: `//~^ cmp_owned`; line 25: `//~^ cmp_owned`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cmp_owned/without_suggestion.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::without_suggestion`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 3.
- Sample expected markers: line 8: `//~^ cmp_owned`; line 13: `//~^ cmp_owned`; line 25: `//~^ cmp_owned`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

