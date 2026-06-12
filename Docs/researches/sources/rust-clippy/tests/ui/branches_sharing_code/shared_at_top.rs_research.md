# Research: sources/rust-clippy/tests/ui/branches_sharing_code/shared_at_top.rs

## Purpose

This Clippy UI fixture exercises `branches_sharing_code` lint behavior in the `shared_at_top` scenario. Active lint configuration in the file targets `clippy::branches_sharing_code` or closely related lint interactions. The source contains 8 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn simple_examples`, `fn simple_but_suggestion_is_invalid`, `fn check_if_same_than_else_mask`, `fn pf_local_with_inferred_type_issue7053`, `fn main`, `fn foo`, `fn share_on_top`, `macro qux`, `mod issue14873`.
- Crate/item attributes include `#![deny(clippy::branches_sharing_code, clippy::if_same_then_else)]`, `#![allow(dead_code)]`, `#![allow(clippy::mixed_read_write_in_expression, clippy::uninlined_format_args)]`, `#[allow(clippy::if_same_then_else)]`, `#[allow(clippy::vec_init_then_push)]`.
- Important exercised APIs include vector collections, Rust `as` casts.

## Control Flow

- The exercised control-flow forms include if/else branches, macros.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 4: `//@no-rustfix`; line 11: `if true {`; line 12: `//~^ branches_sharing_code`; line 20: `// Else if`; line 21: `if x == 0 {`; line 22: `//~^ branches_sharing_code`.

## Dependencies

- Local/import dependencies: `use `some problems due to moved values fn simple_but_suggestion_is_invalid() {     let x = 10``, `use `used_value_name is getting used again     let used_value_name = 19``, `use ``IF_SAME_THEN_ELSE` is allowed here")``.

## Integration Points

- Located in Clippy UI test tree at `branches_sharing_code/shared_at_top.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::branches_sharing_code`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix`.
- Expected diagnostic marker count: 8.
- Sample expected markers: line 12: `//~^ branches_sharing_code`; line 22: `//~^ branches_sharing_code`; line 44: `//~^ branches_sharing_code`; line 64: `//~^ branches_sharing_code`; line 80: `//~^ branches_sharing_code`; line 98: `//~^ branches_sharing_code`; plus 2 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

