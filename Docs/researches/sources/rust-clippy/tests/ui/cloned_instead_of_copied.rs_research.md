# Research: sources/rust-clippy/tests/ui/cloned_instead_of_copied.rs

## Purpose

This Clippy UI fixture exercises `cloned_instead_of_copied` lint behavior. Active lint configuration in the file targets `clippy::cloned_instead_of_copied` or closely related lint interactions. The source contains 8 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn msrv_1_34`, `fn msrv_1_35`, `fn msrv_1_36`.
- Crate/item attributes include `#![warn(clippy::cloned_instead_of_copied)]`, `#![allow(unused)]`, `#![allow(clippy::useless_vec)]`.
- Important exercised APIs include boxed values and `Box` constructors, vector collections, string, byte, or character iterator APIs.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 8: `//~^ cloned_instead_of_copied`; line 10: `//~^ cloned_instead_of_copied`; line 12: `//~^ cloned_instead_of_copied`; line 14: `//~^ cloned_instead_of_copied`; line 16: `//~^ cloned_instead_of_copied`; line 34: `//~^^ cloned_instead_of_copied`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cloned_instead_of_copied.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cloned_instead_of_copied`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 8.
- Sample expected markers: line 8: `//~^ cloned_instead_of_copied`; line 10: `//~^ cloned_instead_of_copied`; line 12: `//~^ cloned_instead_of_copied`; line 14: `//~^ cloned_instead_of_copied`; line 16: `//~^ cloned_instead_of_copied`; line 34: `//~^^ cloned_instead_of_copied`; plus 2 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

