# Research: sources/rust-clippy/tests/ui/branches_sharing_code/false_positives.rs

## Purpose

This Clippy UI fixture exercises `branches_sharing_code` lint behavior in the `false_positives` scenario. Active lint configuration in the file targets `clippy::if_same_then_else` or closely related lint interactions. Compiletest mode signals present in the file include check-pass. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn bar`, `fn baz`, `fn foo`, `fn main`, `struct FooBar`, `impl FooBar`.
- Crate/item attributes include `#![allow(dead_code)]`, `#![deny(clippy::if_same_then_else, clippy::branches_sharing_code)]`.
- Important exercised APIs include vector collections, interior mutability types.

## Control Flow

- The exercised control-flow forms include if/else branches, loops, macros, trait impls.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Named scenario functions include `bar`, `foo`; they isolate historical issues or false-positive cases.
- Representative control/test lines: line 1: `//@ check-pass`; line 18: `if true {`; line 38: `let _ = if true {`; line 48: `let _ = if true {`; line 53: `} else if *l == 0 {`; line 67: `if true {`.

## Dependencies

- Local/import dependencies: `use `std::sync::Mutex``.

## Integration Points

- Located in Clippy UI test tree at `branches_sharing_code/false_positives.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::if_same_then_else`.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- Macro-originated spans can create false positives, missed lints, or wrong suggestions if expansion handling changes.

## Test/Build Signals

- Compiletest directives: `//@ check-pass`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

