# Research: sources/rust-clippy/tests/ui/borrow_box.rs

## Purpose

This Clippy UI fixture exercises `borrowed_box` lint behavior. Active lint configuration in the file targets `clippy::borrowed_box` or closely related lint interactions. The source contains 10 expected-diagnostic marker(s), so the file is meant to pin exact lint emission locations.

## Important APIs/Data Structures

- Declared items include `fn test1`, `fn test2`, `fn test4`, `fn test5`, `fn test6`, `fn test8`, `fn test9`, `fn test10`, `fn test13`, `fn test14`, `fn test15`, `fn test16`, `fn test17`, `fn test18`, `fn test19`, `fn test20`, `fn f`, `fn main`, `struct Test3`, `struct Test7`, plus 11 more.
- Crate/item attributes include `#![deny(clippy::borrowed_box)]`, `#![allow(dead_code, unused_variables)]`, `#![allow( clippy::uninlined_format_args, clippy::disallowed_names, clippy::needless_pass_by_ref_mut, clippy::needless...`, `#[allow(clippy::borrowed_box)]`.
- Important exercised APIs include boxed values and `Box` constructors, vector collections, Rust `as` casts.

## Control Flow

- The exercised control-flow forms include if/else branches, macros, trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `test1`, `test2`, `test4`, `test5`, `test6`, `test8`, `test9`, `test10`, `test13`, `test14`, `test15`, `test16`, `test17`, `test18`, plus 3 more; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 26: `//~^ borrowed_box`; line 31: `//~^ borrowed_box`; line 36: `//~^ borrowed_box`; line 88: `// This cannot be accomplished if "&mut [i32]" is passed,`; line 97: `//~^ borrowed_box`; line 100: `//~^ borrowed_box`.

## Dependencies

- Local/import dependencies: `use `std::fmt::Display``, `use `std::any::Any``.

## Integration Points

- Located in Clippy UI test tree at `borrow_box.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::borrowed_box`.

## Risks

- Expected diagnostics are span-sensitive; small formatting or macro expansion changes can require `.stderr` updates or marker moves.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- No `//@` compiletest directives are present; default Clippy UI test behavior applies.
- Expected diagnostic marker count: 10.
- Sample expected markers: line 26: `//~^ borrowed_box`; line 31: `//~^ borrowed_box`; line 36: `//~^ borrowed_box`; line 97: `//~^ borrowed_box`; line 100: `//~^ borrowed_box`; line 103: `//~^ borrowed_box`; plus 4 more.
- The UI harness compares emitted diagnostics against inline markers and/or generated stderr baselines.

