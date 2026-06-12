# Research: sources/rust-clippy/tests/ui/cast_raw_slice_pointer_cast.rs

## Purpose

This Clippy UI fixture exercises `cast_slice_from_raw_parts` lint behavior. Active lint configuration in the file targets `clippy::cast_slice_from_raw_parts` or closely related lint interactions. The source contains 13 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn require_raw_slice_ptr`, `fn main`, `const fn`, `const u8`, `const context`, `const PTR`, `const MPTR`.
- Crate/item attributes include `#![warn(clippy::cast_slice_from_raw_parts)]`.
- Important exercised APIs include vector collections, Rust `as` casts, raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include unsafe blocks, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 9: `let _: *const [u8] = unsafe { std::slice::from_raw_parts(ptr, 1) as *const [u8] };`; line 10: `//~^ cast_slice_from_raw_parts`; line 11: `let _: *const [u8] = unsafe { std::slice::from_raw_parts_mut(mptr, 1) as *mut [u8] };`; line 12: `//~^ cast_slice_from_raw_parts`; line 13: `let _: *const [u8] = unsafe { std::slice::from_raw_parts(ptr, 1) } as *const [u8];`; line 14: `//~^ cast_slice_from_raw_parts`.

## Dependencies

- Local/import dependencies: `use `core::slice``, `use `slice as one``, `use `std::slice``.

## Integration Points

- Located in Clippy UI test tree at `cast_raw_slice_pointer_cast.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_slice_from_raw_parts`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Raw pointer or `unsafe` examples can be invalidated by Rust type-checking or provenance rule changes independent of Clippy logic.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 13.
- Sample expected markers: line 10: `//~^ cast_slice_from_raw_parts`; line 12: `//~^ cast_slice_from_raw_parts`; line 14: `//~^ cast_slice_from_raw_parts`; line 18: `//~^ cast_slice_from_raw_parts`; line 21: `//~^ cast_slice_from_raw_parts`; line 26: `//~^ cast_slice_from_raw_parts`; plus 7 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

