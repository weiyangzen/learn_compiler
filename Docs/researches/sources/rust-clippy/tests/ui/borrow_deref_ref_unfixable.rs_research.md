# Research: sources/rust-clippy/tests/ui/borrow_deref_ref_unfixable.rs

## Purpose

This Clippy UI fixture exercises `borrow_deref_ref_unfixable` lint behavior. Active lint configuration in the file targets `clippy::borrow_deref_ref_unfixable` or closely related lint interactions. The source contains 1 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn two_helps`, `mod should_lint`.
- Crate/item attributes include `#![allow(dead_code, unused_variables)]`.
- Important exercised APIs include string, byte, or character iterator APIs.

## Control Flow

- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 1: `//@no-rustfix: overlapping suggestions`; line 10: `//~^ borrow_deref_ref`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `borrow_deref_ref_unfixable.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::borrow_deref_ref_unfixable`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix: overlapping suggestions`.
- Expected diagnostic marker count: 1.
- Sample expected markers: line 10: `//~^ borrow_deref_ref`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

