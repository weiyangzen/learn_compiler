# Research: sources/rust-clippy/tests/ui/borrow_and_ref_as_ptr.rs

## Purpose

This Clippy UI fixture exercises `ref_as_ptr` lint behavior. Active lint configuration in the file targets `clippy::ref_as_ptr` or closely related lint interactions. The source contains 2 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn f`, `fn main`, `const _`.
- Crate/item attributes include `#![warn(clippy::ref_as_ptr, clippy::borrow_as_ptr)]`.
- Important exercised APIs include Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `f`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 10: `//~^ borrow_as_ptr`; line 12: `//~^ borrow_as_ptr`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `borrow_and_ref_as_ptr.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::ref_as_ptr`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 2.
- Sample expected markers: line 10: `//~^ borrow_as_ptr`; line 12: `//~^ borrow_as_ptr`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

