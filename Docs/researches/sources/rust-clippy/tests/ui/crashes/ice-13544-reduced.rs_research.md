# Research: sources/rust-clippy/tests/ui/crashes/ice-13544-reduced.rs

## Purpose

This Clippy UI fixture exercises crash regression coverage for `ice_13544_reduced`. Active lint configuration in the file targets `clippy::significant_drop_tightening` or closely related lint interactions. Compiletest mode signals present in the file include check-pass. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn f`, `fn main`, `struct S`, `trait Trait`, `const S`, `type Assoc`.
- Crate/item attributes include `#![warn(clippy::significant_drop_tightening)]`, `#![allow(unused, clippy::no_effect)]`.
- Important exercised APIs include raw pointer and address-taking APIs.

## Control Flow

- The exercised control-flow forms include const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `f`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@ check-pass`.

## Dependencies

- Local/import dependencies: `use `std::marker::PhantomData``.

## Integration Points

- Located in Clippy UI test tree at `crashes/ice-13544-reduced.rs`, so compiletest treats it as an individual UI fixture.
- Part of the crash-regression suite; its main integration contract is that Clippy must analyze it without panicking or producing unstable diagnostics.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- As a historical ICE regression, simplification can accidentally remove the compiler state that originally triggered the crash.

## Test/Build Signals

- Compiletest directives: `//@ check-pass`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

