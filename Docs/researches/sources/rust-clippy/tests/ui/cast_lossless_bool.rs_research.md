# Research: sources/rust-clippy/tests/ui/cast_lossless_bool.rs

## Purpose

This Clippy UI fixture exercises `cast_lossless` lint behavior. Active lint configuration in the file targets `clippy::cast_lossless` or closely related lint interactions. The source contains 15 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn abc`, `fn convert`, `fn msrv_1_27`, `fn msrv_1_28`, `struct A`, `impl A`, `const fn`, `const fns`, `mod cast_lossless_in_impl`, `type U8`.
- Crate/item attributes include `#![allow(dead_code)]`, `#![warn(clippy::cast_lossless)]`.
- Important exercised APIs include Rust `as` casts.

## Control Flow

- The exercised control-flow forms include if/else branches, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 9: `//~^ cast_lossless`; line 11: `//~^ cast_lossless`; line 13: `//~^ cast_lossless`; line 15: `//~^ cast_lossless`; line 17: `//~^ cast_lossless`; line 19: `//~^ cast_lossless`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cast_lossless_bool.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_lossless`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 15.
- Sample expected markers: line 9: `//~^ cast_lossless`; line 11: `//~^ cast_lossless`; line 13: `//~^ cast_lossless`; line 15: `//~^ cast_lossless`; line 17: `//~^ cast_lossless`; line 19: `//~^ cast_lossless`; plus 9 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

