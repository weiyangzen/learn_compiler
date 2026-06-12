# Research: sources/rust-clippy/tests/ui/crate_level_checks/no_std_main_recursion.rs

## Purpose

This Clippy UI fixture exercises crate-level Clippy behavior for `no_std_main_recursion`. Active lint configuration in the file targets `clippy::main_recursion` or closely related lint interactions. Compiletest mode signals present in the file include no_std. The source has no explicit `//~` diagnostic markers, so success usually means the fixture compiles cleanly or does not ICE under its directives.

## Important APIs/Data Structures

- Declared items include `fn main`, `fn panic`.
- Crate/item attributes include `#![no_std]`, `#[warn(clippy::main_recursion)]`, `#[allow(unconditional_recursion)]`.

## Control Flow

- The exercised control-flow forms include loops.
- `main` is the primary compiletest entry point and usually sequences small lint examples.
- Representative control/test lines: line 1: `//@check-pass`; line 2: `//@compile-flags: -Cpanic=abort`; line 12: `loop {}`.

## Dependencies

- The crate is compiled under `#![no_std]`, so it intentionally avoids normal `std` prelude assumptions.
- Compiletest directives affecting dependencies/build: `//@compile-flags: -Cpanic=abort`.

## Integration Points

- Located in Clippy UI test tree at `crate_level_checks/no_std_main_recursion.rs`, so compiletest treats it as an individual UI fixture.
- It integrates with Clippy through lint attributes and compiletest expected-output comparison for `clippy::main_recursion`.

## Risks

- Absence of explicit diagnostic markers makes the main risk a missed regression where Clippy starts warning unexpectedly or ICEs.
- `no_std`/`no_core` setup is sensitive to lang item, prelude, and target assumptions.

## Test/Build Signals

- Compiletest directives: `//@check-pass`, `//@compile-flags: -Cpanic=abort`.
- Expected diagnostic marker count: 0.
- The `check-pass` signal means this fixture should compile successfully under Clippy without expected error output.

