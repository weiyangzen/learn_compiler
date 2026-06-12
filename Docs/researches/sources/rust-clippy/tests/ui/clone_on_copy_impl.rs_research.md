# Research: sources/rust-clippy/tests/ui/clone_on_copy_impl.rs

## Purpose

This Clippy UI fixture exercises `clone_on_copy_impl` lint behavior. Active lint configuration in the file targets `clippy::clone_on_copy_impl` or closely related lint interactions. Compiletest mode signals present in the file include check-pass. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn clone`, `fn main`, `struct Key`, `impl Copy for Key<T>`, `impl Clone for Key<T>`, `static str`.
- Crate/item attributes include `#![allow(clippy::non_canonical_clone_impl)]`.
- Important exercised APIs include `Clone`/`Copy` behavior.

## Control Flow

- The exercised control-flow forms include trait impls, const/static evaluation.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 1: `//@ check-pass`.

## Dependencies

- Local/import dependencies: `use `std::fmt``, `use `std::marker::PhantomData``.

## Integration Points

- Located in Clippy UI test tree at `clone_on_copy_impl.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::clone_on_copy_impl`.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.

## Test/Build Signals

- Compiletest directives: `//@ check-pass`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

