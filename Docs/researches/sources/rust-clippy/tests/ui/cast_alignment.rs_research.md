# Research: sources/rust-clippy/tests/ui/cast_alignment.rs

## Purpose

This Clippy UI fixture exercises `cast_ptr_alignment` lint behavior. Active lint configuration in the file targets `clippy::cast_ptr_alignment` or closely related lint interactions. The source contains 4 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `const u8`, `const u16`, `const u32`, `const std`, `const libc`.
- Crate/item attributes include `#![feature(core_intrinsics)]`, `#![warn(clippy::cast_ptr_alignment)]`, `#![allow( clippy::no_effect, clippy::unnecessary_operation, clippy::cast_lossless, clippy::borrow_as_ptr )]`.
- Important exercised APIs include Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include unsafe blocks, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 17: `//~^ cast_ptr_alignment`; line 20: `//~^ cast_ptr_alignment`; line 24: `//~^ cast_ptr_alignment`; line 27: `//~^ cast_ptr_alignment`; line 44: `unsafe {`.

## Dependencies

- Nightly feature gates used: `core_intrinsics`.

## Integration Points

- Located in Clippy UI test tree at `cast_alignment.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_ptr_alignment`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 4.
- Sample expected markers: line 17: `//~^ cast_ptr_alignment`; line 20: `//~^ cast_ptr_alignment`; line 24: `//~^ cast_ptr_alignment`; line 27: `//~^ cast_ptr_alignment`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

