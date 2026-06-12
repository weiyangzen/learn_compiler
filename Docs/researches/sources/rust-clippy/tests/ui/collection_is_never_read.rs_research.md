# Research: sources/rust-clippy/tests/ui/collection_is_never_read.rs

## Purpose

This Clippy UI fixture exercises `collection_is_never_read` lint behavior. Active lint configuration in the file targets `clippy::collection_is_never_read` or closely related lint interactions. The source contains 20 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn not_a_collection`, `fn no_access_at_all`, `fn write_without_read`, `fn read_without_write`, `fn write_and_read`, `fn write_after_read`, `fn write_before_reassign`, `fn read_in_closure`, `fn write_in_closure`, `fn read_in_format`, `fn shadowing_1`, `fn shadowing_2`, `fn fake_read_1`, `fn fake_read_2`, `fn assignment`, `fn self_assignment`, `fn method_argument_but_not_target`, `fn my_method`, `fn insert_is_not_a_read`, plus 16 more.
- Crate/item attributes include `#![allow(unused, clippy::useless_vec)]`, `#![warn(clippy::collection_is_never_read)]`, `#[allow(clippy::let_unit_value)]`, `#[allow(clippy::self_assignment)]`, `#[allow(clippy::ptr_arg)]`.
- Important exercised APIs include vector collections, string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, closures, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`, `issue11783`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 22: `//~^ collection_is_never_read`; line 63: `//~^ collection_is_never_read`; line 80: `//~^ collection_is_never_read`; line 87: `//~^ collection_is_never_read`; line 97: `//~^ collection_is_never_read`; line 105: `//~^ collection_is_never_read`.

## Dependencies

- Local/import dependencies: `use `std::collections::{HashMap, HashSet}``, `use `case for `collection_is_never_read`.     let mut x = HashMap::new()``.

## Integration Points

- Located in Clippy UI test tree at `collection_is_never_read.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::collection_is_never_read`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 20.
- Sample expected markers: line 22: `//~^ collection_is_never_read`; line 63: `//~^ collection_is_never_read`; line 80: `//~^ collection_is_never_read`; line 87: `//~^ collection_is_never_read`; line 97: `//~^ collection_is_never_read`; line 105: `//~^ collection_is_never_read`; plus 14 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

