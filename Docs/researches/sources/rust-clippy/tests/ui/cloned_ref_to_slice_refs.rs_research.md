# Research: sources/rust-clippy/tests/ui/cloned_ref_to_slice_refs.rs

## Purpose

This Clippy UI fixture exercises `cloned_ref_to_slice_refs` lint behavior. Active lint configuration in the file targets `clippy::cloned_ref_to_slice_refs` or closely related lint interactions. The source contains 11 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn issue16320`, `fn fmt`, `fn deref`, `fn wrongly_unmangled_macros`, `struct Data`, `struct Point`, `struct BetterString`, `struct A`, `struct Wrapper`, `impl std::fmt::Display for A`, `impl Deref for Wrapper<T>`, `macro accessor`, `type Target`.
- Crate/item attributes include `#![allow(clippy::borrow_deref_ref)]`, `#![warn(clippy::cloned_ref_to_slice_refs)]`.
- Important exercised APIs include string, byte, or character iterator APIs, `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `issue16320`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 11: `let _ = &[data_ref.clone()]; //~ cloned_ref_to_slice_refs`; line 15: `let _ = &[Data.clone()]; //~ cloned_ref_to_slice_refs`; line 22: `let _ = &[Point(0, 0).clone()]; //~ cloned_ref_to_slice_refs`; line 74: `//~^ cloned_ref_to_slice_refs`; line 76: `//~^ cloned_ref_to_slice_refs`; line 80: `//~^ cloned_ref_to_slice_refs`.

## Dependencies

- Local/import dependencies: `use `std::sync::Arc``, `use `std::ffi::OsString``, `use `std::ops::Deref``, `use `std::path::PathBuf``.

## Integration Points

- Located in Clippy UI test tree at `cloned_ref_to_slice_refs.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cloned_ref_to_slice_refs`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 11.
- Sample expected markers: line 11: `let _ = &[data_ref.clone()]; //~ cloned_ref_to_slice_refs`; line 15: `let _ = &[Data.clone()]; //~ cloned_ref_to_slice_refs`; line 22: `let _ = &[Point(0, 0).clone()]; //~ cloned_ref_to_slice_refs`; line 74: `//~^ cloned_ref_to_slice_refs`; line 76: `//~^ cloned_ref_to_slice_refs`; line 80: `//~^ cloned_ref_to_slice_refs`; plus 5 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

