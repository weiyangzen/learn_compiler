# Research: sources/rust-clippy/tests/ui/branches_sharing_code/shared_at_top_and_bottom.rs

## Purpose

This Clippy UI fixture exercises `branches_sharing_code` lint behavior in the `shared_at_top_and_bottom` scenario. Active lint configuration in the file targets `clippy::branches_sharing_code` or closely related lint interactions. The source contains 6 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn overlapping_eq_regions`, `fn complexer_example`, `fn gen_id`, `fn process_data`, `fn added_note_for_expression_use`, `fn main`, `fn foo`, `fn share_on_top_and_bottom`, `struct DataPack`, `macro qux`, `mod issue14873`.
- Crate/item attributes include `#![deny(clippy::branches_sharing_code, clippy::if_same_then_else)]`, `#![allow(dead_code)]`.
- Important exercised APIs include vector collections, string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include if/else branches, closures, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 3: `//@no-rustfix`; line 4: `// branches_sharing_code at the top and bottom of the if blocks`; line 16: `if x == 7 {`; line 17: `//~^ branches_sharing_code`; line 34: `if x == 99 {`; line 35: `//~^ branches_sharing_code`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `branches_sharing_code/shared_at_top_and_bottom.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::branches_sharing_code`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix`.
- Expected diagnostic marker count: 6.
- Sample expected markers: line 17: `//~^ branches_sharing_code`; line 35: `//~^ branches_sharing_code`; line 66: `//~^ branches_sharing_code`; line 101: `//~^ branches_sharing_code`; line 115: `//~^ branches_sharing_code`; line 158: `//~^ branches_sharing_code`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

