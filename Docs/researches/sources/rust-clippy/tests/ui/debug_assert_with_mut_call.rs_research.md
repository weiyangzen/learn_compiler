# Research: sources/rust-clippy/tests/ui/debug_assert_with_mut_call.rs

## Purpose

This Clippy UI fixture exercises `debug_assert_with_mut_call` lint behavior. Active lint configuration in the file targets `clippy::debug_assert_with_mut_call` or closely related lint interactions. The source contains 28 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn bool_self_ref`, `fn bool_self_mut`, `fn bool_self_ref_arg_ref`, `fn bool_self_ref_arg_mut`, `fn bool_self_mut_arg_ref`, `fn bool_self_mut_arg_mut`, `fn u32_self_ref`, `fn u32_self_mut`, `fn u32_self_ref_arg_ref`, `fn u32_self_ref_arg_mut`, `fn u32_self_mut_arg_ref`, `fn u32_self_mut_arg_mut`, `fn bool_ref`, `fn bool_mut`, `fn u32_ref`, `fn u32_mut`, `fn func_non_mutable`, `fn func_mutable`, `fn method_non_mutable`, `fn method_mutable`, plus 5 more.
- Crate/item attributes include `#![feature(custom_inner_attributes)]`, `#![warn(clippy::debug_assert_with_mut_call)]`, `#![allow(clippy::redundant_closure_call, clippy::get_first)]`.
- Important exercised APIs include vector collections.

## Control Flow

- The exercised control-flow forms include closures, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 43: `//~^ debug_assert_with_mut_call`; line 47: `//~^ debug_assert_with_mut_call`; line 51: `//~^ debug_assert_with_mut_call`; line 54: `//~^ debug_assert_with_mut_call`; line 58: `//~^ debug_assert_with_mut_call`; line 61: `//~^ debug_assert_with_mut_call`.

## Dependencies

- Nightly feature gates used: `custom_inner_attributes`.

## Integration Points

- Located in Clippy UI test tree at `debug_assert_with_mut_call.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::debug_assert_with_mut_call`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 28.
- Sample expected markers: line 43: `//~^ debug_assert_with_mut_call`; line 47: `//~^ debug_assert_with_mut_call`; line 51: `//~^ debug_assert_with_mut_call`; line 54: `//~^ debug_assert_with_mut_call`; line 58: `//~^ debug_assert_with_mut_call`; line 61: `//~^ debug_assert_with_mut_call`; plus 22 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

