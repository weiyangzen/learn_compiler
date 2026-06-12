# Research: sources/rust-clippy/tests/ui/branches_sharing_code/shared_at_bottom.rs

## Purpose

This Clippy UI fixture exercises `branches_sharing_code` lint behavior in the `shared_at_bottom` scenario. Active lint configuration in the file targets `clippy::if_same_then_else` or closely related lint interactions. The source contains 16 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn simple_examples`, `fn simple_but_suggestion_is_invalid`, `fn not_moveable_due_to_value_scope`, `fn added_note_for_expression_use`, `fn test_suggestion_with_weird_formatting`, `fn fp_test`, `fn fp_if_let_issue7054`, `fn main`, `fn foo`, `fn share_on_bottom`, `fn issue15004`, `fn issue15347`, `macro qux`, `const B`, `const A`, `const C`, `static A`, `mod issue14873`, `type ISize`.
- Crate/item attributes include `#![deny(clippy::if_same_then_else, clippy::branches_sharing_code)]`, `#![allow( clippy::equatable_if_let, clippy::uninlined_format_args, clippy::redundant_pattern_matching, dead_code )]`.
- Important exercised APIs include string, byte, or character iterator APIs, Rust `as` casts.

## Control Flow

- The exercised control-flow forms include if/else branches, macros, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `test_suggestion_with_weird_formatting`, `foo`, `issue15004`, `issue15347`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 8: `//@no-rustfix`; line 14: `let _ = if x == 7 {`; line 36: `//~^ branches_sharing_code`; line 42: `// Else if block`; line 43: `if x == 9 {`; line 47: `} else if x == 8 {`.

## Dependencies

- Local/import dependencies: `use `I use the value `z`: `{}`", z)``, `use `I know: `outer_scope_value`: '{}'",             outer_scope_value         )``, `use `some problems due to moved values fn simple_but_suggestion_is_invalid() {     let x = 16``, `use `std::num::NonZeroIsize``.

## Integration Points

- Located in Clippy UI test tree at `branches_sharing_code/shared_at_bottom.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::if_same_then_else`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@no-rustfix`.
- Expected diagnostic marker count: 16.
- Sample expected markers: line 36: `//~^ branches_sharing_code`; line 56: `//~^ branches_sharing_code`; line 74: `//~^ branches_sharing_code`; line 87: `//~^ branches_sharing_code`; line 104: `//~^ branches_sharing_code`; line 119: `//~^ branches_sharing_code`; plus 10 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

