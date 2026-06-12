# Research: sources/rust-clippy/tests/ui/crashes/inherent_impl.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `inherent_impl`. Active lint configuration in the file targets `clippy::multiple_inherent_impl` or closely related lint interactions. Compiletest mode signals present in the file include check-pass. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn foo`, `fn bar`, `fn main`, `struct MyStruct`, `impl $struct`, `macro impl_foo`, `macro impl_bar`.
- Crate/item attributes include `#![deny(clippy::multiple_inherent_impl)]`.

## Control Flow

- The exercised control-flow forms include macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `foo`, `bar`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@ check-pass`.

## Dependencies

- No explicit local module, auxiliary crate, or special feature dependency is visible; the fixture mainly depends on Rust core/std and the Clippy lint pass under test.

## Integration Points

- Located in Clippy UI test tree at `crashes/inherent_impl.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@ check-pass`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

