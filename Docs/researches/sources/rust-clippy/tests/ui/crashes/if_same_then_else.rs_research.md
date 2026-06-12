# Research: sources/rust-clippy/tests/ui/crashes/if_same_then_else.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `if_same_then_else`. Active lint configuration in the file targets `clippy::if_same_then_else` or closely related lint interactions. Compiletest mode signals present in the file include check-pass. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn foo`, `static str`.
- Crate/item attributes include `#![deny(clippy::if_same_then_else)]`.

## Control Flow

- The exercised control-flow forms include if/else branches, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@ check-pass`; line 10: `if a == b {`; line 12: `} else if a > b {`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crashes/if_same_then_else.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.

## Test/Build Signals

- Compiletest directives: `//@ check-pass`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

