# Research: sources/rust-clippy/tests/ui/branches_sharing_code/valid_if_blocks.rs

## Purpose

This Clippy UI fixture exercises `branches_sharing_code` lint behavior in the `valid_if_blocks` scenario. Active lint configuration in the file targets `clippy::branches_sharing_code` or closely related lint interactions. The source contains 5 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn valid_examples`, `fn trigger_other_lint`, `fn main`.
- Crate/item attributes include `#![deny(clippy::branches_sharing_code, clippy::if_same_then_else)]`, `#![allow(dead_code)]`, `#![allow( clippy::mixed_read_write_in_expression, clippy::uninlined_format_args, clippy::needless_else )]`.

## Control Flow

- The exercised control-flow forms include if/else branches, closures, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 9: `// This tests valid if blocks that shouldn't trigger the lint`; line 17: `if x == 9 {`; line 36: `if x == 2 {`; line 44: `} else if x == 9 {`; line 54: `// Overlapping statements only in else if blocks -> Don't lint`; line 55: `if x == 0 {`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `branches_sharing_code/valid_if_blocks.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::branches_sharing_code`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 5.
- Sample expected markers: line 112: `//~^^^ if_same_then_else`; line 130: `//~^^^^^^^^^ if_same_then_else`; line 134: `//~^ if_same_then_else`; line 149: `//~^^^^^^^^^ if_same_then_else`; line 158: `//~^^^^^ if_same_then_else`.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

