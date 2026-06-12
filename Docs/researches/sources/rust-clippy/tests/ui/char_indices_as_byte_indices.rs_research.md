# Research: sources/rust-clippy/tests/ui/char_indices_as_byte_indices.rs

## Purpose

This Clippy UI fixture exercises `char_indices_as_byte_indices` lint behavior. Active lint configuration in the file targets `clippy::char_indices_as_byte_indices` or closely related lint interactions. The source contains 7 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn use_index`, `fn bad`, `fn good`, `fn main`, `trait StrExt`, `trait prim`, `impl StrExt for str`.
- Crate/item attributes include `#![warn(clippy::char_indices_as_byte_indices)]`, `#[expect]`, `#[allow(clippy::char_indices_as_byte_indices)]`.
- Important exercised APIs include string, byte, or character iterator APIs, Rust `as` casts, `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include loops, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 13: `//~^ char_indices_as_byte_indices`; line 15: `//~^ char_indices_as_byte_indices`; line 19: `//~^ char_indices_as_byte_indices`; line 27: `for c in prim.chars().enumerate() {`; line 29: `//~^ char_indices_as_byte_indices`; line 31: `//~^ char_indices_as_byte_indices`.

## Dependencies

- Local/import dependencies: `use `std::hint::black_box(idx)``.

## Integration Points

- Located in Clippy UI test tree at `char_indices_as_byte_indices.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::char_indices_as_byte_indices`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 7.
- Sample expected markers: line 13: `//~^ char_indices_as_byte_indices`; line 15: `//~^ char_indices_as_byte_indices`; line 19: `//~^ char_indices_as_byte_indices`; line 29: `//~^ char_indices_as_byte_indices`; line 31: `//~^ char_indices_as_byte_indices`; line 36: `//~^ char_indices_as_byte_indices`; plus 1 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

