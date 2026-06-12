# Research: sources/rust-clippy/tests/ui/cast_lossless_integer_unfixable.rs

## Purpose

This Clippy UI fixture exercises `cast_lossless` lint behavior. Active lint configuration in the file targets `clippy::cast_lossless` or closely related lint interactions. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn issue15348`, `macro zero`.
- Crate/item attributes include `#![warn(clippy::cast_lossless)]`.

## Control Flow

- The exercised control-flow forms include macros.
- Named scenario functions include `issue15348`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@check-pass`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `cast_lossless_integer_unfixable.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::cast_lossless`.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@check-pass`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

