# Research: sources/rust-clippy/tests/ui/borrow_as_ptr_no_std.rs

## Purpose

This Clippy UI fixture exercises `borrow_as_ptr` lint behavior. Active lint configuration in the file targets `clippy::borrow_as_ptr` or closely related lint interactions. Compiletest mode signals present in the file include no_std. The source contains 2 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `const u8`, `const i32`.
- Crate/item attributes include `#![warn(clippy::borrow_as_ptr)]`, `#![no_std]`, `#![crate_type = "lib"]`.
- Important exercised APIs include Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 9: `//~^ borrow_as_ptr`; line 13: `//~^ borrow_as_ptr`.

## Dependencies

- The crate is compiled under `#![no_std]`, so it intentionally avoids normal `std` prelude assumptions.

## Integration Points

- Located in Clippy UI test tree at `borrow_as_ptr_no_std.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::borrow_as_ptr`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.
- `no_std`/`no_core` setup is sensitive to lang item, prelude, and target assumptions.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 2.
- Sample expected markers: line 9: `//~^ borrow_as_ptr`; line 13: `//~^ borrow_as_ptr`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

