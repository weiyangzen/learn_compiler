# Research: sources/rust-clippy/tests/ui/crashes/match_same_arms_const.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `match_same_arms_const`. Active lint configuration in the file targets `clippy::match_same_arms` or closely related lint interactions. Compiletest mode signals present in the file include check-pass. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn price`, `fn main`, `const PRICE_OF_SWEETS`, `const PRICE_OF_KINDNESS`, `const PRICE_OF_DRINKS`.
- Crate/item attributes include `#![deny(clippy::match_same_arms)]`.
- Important exercised APIs include string, byte, or character iterator APIs.

## Control Flow

- The exercised control-flow forms include match expressions, macros, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 1: `//@ check-pass`; line 12: `match thing {`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crashes/match_same_arms_const.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@ check-pass`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

