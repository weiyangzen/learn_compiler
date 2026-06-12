# Research: sources/rust/library/compiler-builtins/crates/symbol-check/tests/input/duplicates.rs

## Purpose

This no_std fixture defines duplicate-prone exported symbols used to verify duplicate symbol detection.

## Important APIs/Data Structures

It defines `IDUP`, `FDUP`, and `fndup` with `#[unsafe(no_mangle)]` so symbol names are stable and global.

## Control Flow

The test suite compiles this file twice, once into an rlib and once into an object, then merges both into one archive so the same global symbols appear in multiple members.

## Dependencies

Dependencies are only core/no_std code generation and rustc's no_mangle export behavior.

## Integration Points

It is a negative fixture for `tests/all.rs::test_duplicates`.

## Risks

If object archiving behavior differs by platform, constructing the duplicate archive may need target-specific handling, which the test already partly accounts for.

## Test/Build Signals

The expected signal is symbol-check failure listing duplicate symbols including `IDUP`, `FDUP`, and `fndup`.
