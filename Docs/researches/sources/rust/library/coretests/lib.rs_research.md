# Research: sources/rust/library/coretests/lib.rs

## Purpose

Acts as the library test crate root by including the shared `tests` module tree.

## Important APIs and Data Structures

The only item is `mod tests;`.

## Control Flow

No runtime control flow exists in this file. Compile-time module loading delegates all tests to the `tests` directory module tree.

## Dependencies

Depends on the sibling `tests` module hierarchy.

## Integration Points

This is the integration point for compiling coretests as a test crate.

## Risks

Risk is limited to module path drift or missing test module files.

## Test and Build Signals

Build signal is successful resolution of `tests`. Test signal is discovery and execution of child `#[test]` functions.
