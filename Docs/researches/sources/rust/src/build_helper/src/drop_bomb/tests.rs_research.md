# Research: sources/rust/src/build_helper/src/drop_bomb/tests.rs

## Purpose

This file tests the `DropBomb` guard's two core behaviors: armed bombs panic on drop, and defused bombs do not.

## Important APIs and Data Structures

It imports `DropBomb` and defines `test_arm` with `#[should_panic]` plus `test_defuse` for the non-panicking path.

## Control Flow

`test_arm` constructs an armed bomb and lets it leave scope without defusing, expecting the destructor panic. `test_defuse` arms then defuses the guard before scope exit, expecting normal completion.

## Dependencies

It depends on Rust's test harness and the sibling `DropBomb` implementation.

## Integration Points

These tests are the direct safety net for code that relies on drop-time enforcement in build-helper utilities.

## Risks

They cover only the basic drop contract, not behavior during an already-panicking unwind or message formatting edge cases.

## Test and Build Signals

Signals are passing `cargo test -p build_helper drop_bomb` and correct `#[should_panic]` behavior.
