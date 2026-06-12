# Research: sources/rust-clippy/tests/ui/cast_lossless_integer.rs

## Purpose

This Clippy UI fixture exercises `cast_lossless` lint behavior. Active lint configuration in the file targets `clippy::cast_lossless` or closely related lint interactions. The source contains 40 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn abc`, `fn convert`, `fn issue11458`, `fn issue12695`, `fn ty_from_macro`, `struct A`, `enum Test`, `impl A`, `macro sign_cast`, `macro in_macro`, `macro ty`, `const fn`, `const fns`, `const IN_CONST`, `mod cast_lossless_in_impl`, `type I64Alias`.
- Crate/item attributes include `#![allow(clippy::no_effect, clippy::unnecessary_operation, dead_code)]`, `#![warn(clippy::cast_lossless)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- The exercised control-flow forms include if/else branches, macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue11458`, `issue12695`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 9: `//~^ cast_lossless`; line 12: `//~^ cast_lossless`; line 15: `//~^ cast_lossless`; line 18: `//~^ cast_lossless`; line 21: `//~^ cast_lossless`; line 24: `//~^ cast_lossless`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cast_lossless_integer.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_lossless`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 40.
- Sample expected markers: line 9: `//~^ cast_lossless`; line 12: `//~^ cast_lossless`; line 15: `//~^ cast_lossless`; line 18: `//~^ cast_lossless`; line 21: `//~^ cast_lossless`; line 24: `//~^ cast_lossless`; plus 34 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

